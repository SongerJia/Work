# JDK 动态代理与 SPI / ServiceLoader 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（全表 #58 归型）——以 `Proxy.newProxyInstance`/生成的 `$Proxy` 类结构、`InvocationHandler` 调用链、`ServiceLoader` 的内部迭代器与类加载器分支为核心考点；**必须覆盖源码考察**：核心字段、缓存与访问控制、异常包装、懒加载与 TCCL 破坏双亲委派。B 类节选标注 OpenJDK 11u 坐标，A 类示例已沙盒编译实测。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`ProxySpiDemo`，编译连跑 3 次输出逐字一致；SPI 配置文件与实现类均由示例自包含创建，不依赖外部 jar；并发/环境相关量只做布尔断言，不打印代理类哈希、绝对数量或线程池数值）。源码字段、常量与 `javap` 坐标均在本沙盒 JDK 11 实测核过。
> 第一原理：**动态代理在运行期生成实现指定接口的 `$Proxy` 类并把调用统一转给 `InvocationHandler`；ServiceLoader 用 `META-INF/services` 配置 + 类加载器做接口与实现的运行期发现，两者都是「JDK 级扩展点」**——一个把"调用"延后到运行期分派，一个把"实现"延后到运行期发现；因为都越过编译期绑定，才都要面对类加载器、访问控制与缓存问题。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能说清 `$Proxy` 结构、只能代理接口、`InvocationHandler` 三参数与 Object 三方法、SPI 三要素与 ServiceLoader 基本用法 |
| **P6（中级）** | 讲清 `newProxyInstance` 流程与代理类缓存、`UndeclaredThrowableException`、`ServiceLoader` 懒加载/缓存/reload、TCCL 破坏双亲委派与 JDBC 实例 |
| **P7+（高级/架构）** | 打通 JDK 9 模块路径分支（`provides`/`uses`/`ServicesCatalog`/`provider()` 静态工厂）、代理类包名与动态模块、与反射/MethodHandle/CGLIB/JIT 的边界、框架应用与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（以为 JDK 代理能代理类、以为 SPI 靠反射扫描包）
- 第二层 4 题平均 < 7 分 → 会用 API、不懂生成与发现机制
- 第三层 4 题偏低 → 不会按源码坐标归因，上限 P6
- 第四层 5 题（尤其第 15 题综合代码、第 14 题线上排查）→ 有无真实框架/扩展点治理经验的分水岭
- 第五层 4 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 扩展点基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 代理生成链/SPI 发现链/类加载器扎实，P6 水平 |
| 141+ | 源码与版本归因 + 框架经验 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. `$Proxy` 类到底长什么样，为什么只能代理接口？【P5】**
- 高分回答：`Proxy.newProxyInstance(loader, interfaces, h)` 在运行期生成一个 **`public final class $ProxyN extends java.lang.reflect.Proxy implements 指定接口`** 的类，构造器只有 `protected Proxy(InvocationHandler h)` 对应的一个 `(InvocationHandler)` 构造；每个接口方法的方法体都是把 `this.h.invoke(this, mN, args)` 的结果拆箱/强转返回，`mN` 是生成类里的 `static Method` 字段（类初始化时 `Class.forName(...).getMethod(...)` 取得）。因为 Java 单继承、`$Proxy` 已经继承了 `Proxy`，**不能再继承具体类**，所以 JDK 代理只能代理接口；`final` 也断了 CGLIB 式子类增强的路。证据：① 段 `类名=com.sun.proxy.$Proxy0 / isProxyClass=true / final=true / 父类=java.lang.reflect.Proxy`、`接口数=1 / 首个接口=Greeter / getInvocationHandler 非空=true`；⑤ 段 `传具体类 String.class 抛=IllegalArgumentException`。边界：类名前缀与版本/模块相关——**JDK 11 且接口在未命名模块时是 `com.sun.proxy.$Proxy0`**（JDK 11 `Proxy.PROXY_PACKAGE_PREFIX="com.sun.proxy"` 常量可核），命名模块下 JDK 9+ 用动态模块 `jdk.proxyN`（第 9 题）；`Proxy.isProxyClass` 用这个前缀与 `Proxy` 超类判定，不是靠反射看名字。
- 评分：❌ "JDK 代理生成目标类的子类" 3 / ⭕ 继承 Proxy + 实现接口 + final 6 / ✅ 加 `$Proxy` 方法体/mN 静态字段、①⑤ 段实测与类名前缀版本边界 10

**2. `InvocationHandler` 三参数与 Object 三方法怎么转发？【P5】**
- 高分回答：`Object invoke(Object proxy, Method method, Object[] args)`：`proxy` 是**代理对象本身**（不是原始目标）、`method` 是**接口或 Object 上声明的 `Method`**（不是代理类的方法）、`args` 是参数数组（无参时可能为 null）。生成类只覆盖 `Object` 的三个方法——`hashCode()`/`equals(Object)`/`toString()`——并把它们的 `Method` 也交给 handler；其余 `Object` 方法（`getClass`/`wait`/`notify`/`clone` 等）**不转发**，`getClass()` 是 final 方法直接返回 `$Proxy` 的 Class。证据：③ 段 `调用 hi("X")=hi X / handler 收到=hi@Greeter（Method 来自接口而非代理类）`；④ 段 `toString()=PROXY-STR / hashCode()=42 / handler 收到=hashCode@Object`。边界：handler 里对 `proxy` 再调同名方法会**无限递归**栈溢出（第 14 题）；`equals` 的 `Method.getDeclaringClass()` 也是 `Object`，但语义上两个代理相等与否由 handler 决定，不是身份比较；`InvocationTargetException` 是反射 `Method.invoke` 的包装，与代理的 `UndeclaredThrowableException` 不是一回事（《反射》指南第 5 题）。
- 评分：❌ "method 是代理类的方法" 3 / ⭕ 三参数 + 三方法转发 6 / ✅ 加 mN 来源、③④ 段实测、getClass 不转发与递归/异常包装边界 10

**3. SPI 三要素与 ServiceLoader 的基本契约？【P5】**
- 高分回答：**服务接口**（约定）、**实现类**（public、有无参构造）、**配置文件** `META-INF/services/<接口全限定名>`（每行一个实现类全限定名）构成 JDK SPI 三要素；`ServiceLoader.load(S, loader)` 只**构造一个 ServiceLoader 实例并不加载实现**（懒加载），首次 `iterator()`/`stream()`/`findFirst()` 才按配置逐行 `Class.forName(cn, false, loader)` 再实例化并缓存。实现类不满足契约（非 public、非接口子类、无无参构造、配置里类名不存在、IO 失败）统一抛 **`ServiceConfigurationError`（是 Error 不是 Exception）**。证据：⑦ 段 `配置路径=META-INF/services/ProxySpiDemo$SpiService / 发现实现=[Alpha, Beta]`；⑧ 段缓存/`reload`/`stream()`/`findFirst()`；⑩ 段 `配置里写不存在的实现类名，迭代抛=ServiceConfigurationError`；⑩ 段示例的 `call` 捕获 `Throwable` 才能接住 Error。边界：配置文件名用**接口的 binary name**（嵌套接口是 `外层$内层`，⑦ 段实测）；`ServiceLoader` 是 `final class` 且实现 `Iterable<S>`，`load(Class)` 默认用**线程上下文类加载器 TCCL**（第 7 题）；`findFirst()`/`stream()` 是 JDK 9 才有的 API。
- 评分：❌ "SPI 靠扫描包下所有类" 3 / ⭕ 三要素 + 懒加载 6 / ✅ 加 binary name、ServiceConfigurationError 是 Error、⑦⑧⑩ 段实测与 TCCL/版本边界 10

### 第二层：核心机制【区分中级水平】

**4. `Proxy.newProxyInstance` 的逐行流程与代理类缓存？【P6】**
- 高分回答：JDK 11 `newProxyInstance(loader, interfaces, h)` 就四步：`Objects.requireNonNull(h)`；`final Class<?> caller = System.getSecurityManager() == null ? null : Reflection.getCallerClass();`（**caller 是 `Class<?>`，不是 ClassLoader**，仅在开启 SecurityManager 时用于权限校验）；`Constructor<?> cons = getProxyConstructor(caller, loader, interfaces)`；`return newProxyInstance(caller, cons, h)`。私有重载在 `caller != null` 时先 `checkNewProxyPermission`，再 **`cons.newInstance(new Object[]{h})`** 把 handler 塞进 `Proxy.h`（`InvocationTargetException` 的 cause 是 RuntimeException 就原样抛、否则包成 `InternalError`）。`getProxyConstructor` 里才走 `checkProxyAccess`（非 public 接口必须同包、模块可访问性校验）与 **`proxyCache`**（`ClassLoaderValue<Constructor<?>>`，按 loader + 接口列表缓存生成的 `Constructor<?>`），未命中才 `ProxyGenerator.generateProxyClass` 生成字节、`defineClass` 定义代理类、拿到 `(InvocationHandler)` 构造器；**`interfaces.clone()` 在 `getProxyConstructor` 的多接口分支**（`javap -p -c` 的 47 行 `"[Ljava/lang/Class;".clone()`），不在 `newProxyInstance` 里。因为代理类按"接口集合 + 加载器"缓存，所以同参数重复调用拿到**同一个 Class**（只是不同实例、不同 handler）。

**源码节选 · `java.lang.reflect.Proxy` 字段与 `newProxyInstance`（OpenJDK 11u，按 `javap -p -c` 控制流精简摘录）**
```java
private static final Class<?>[] constructorParams = { InvocationHandler.class };
private static final ClassLoaderValue<Constructor<?>> proxyCache = new ClassLoaderValue<>();
protected InvocationHandler h;
private static final String PROXY_PACKAGE_PREFIX = "com.sun.proxy";

public static Object newProxyInstance(ClassLoader loader,
                                      Class<?>[] interfaces,
                                      InvocationHandler h) {
    Objects.requireNonNull(h);
    final Class<?> caller = System.getSecurityManager() == null
                                ? null : Reflection.getCallerClass();
    Constructor<?> cons = getProxyConstructor(caller, loader, interfaces);
    return newProxyInstance(caller, cons, h); // 私有重载：cons.newInstance(new Object[]{h})
}
// getProxyConstructor(caller, loader, interfaces) 内：
//   caller != null 时 checkProxyAccess(caller, loader, interfaces)
//   单接口直接 proxyCache.sub(interface).computeIfAbsent(loader, ...)
//   多接口才 interfaces.clone() 后 Arrays.asList 组成 sub 的 key
```
- 证据：② 段 `同 loader+接口复用同一代理类=true`；`javap -p -c java.lang.reflect.Proxy` 的公开 `newProxyInstance` 字节码（`getSecurityManager` → `Reflection.getCallerClass` → `getProxyConstructor` → 私有重载调用，签名首参为 `Class<?>`）与 `getProxyConstructor` 的 47 行 `"[Ljava/lang/Class;".clone()`；`javap -p -constants` 可核 `constructorParams`/`proxyCache`/`protected InvocationHandler h`/`PROXY_PACKAGE_PREFIX`。边界：`getProxyClass(loader, intfs)` 是 JDK 9 起 **deprecated**（`newProxyInstance` 不废弃）；JDK 8 的缓存是 `WeakHashMap`/`Map<ClassLoader, ...>` 系列，JDK 9 起换成 `ClassLoaderValue`；`checkProxyAccess` 失败抛 `IllegalArgumentException`，与"接口是具体类"的检查同类但不同分支。
- 评分：❌ "每次 newProxyInstance 都生成新类" 3 / ⭕ 缓存 + 构造器注入 h 6 / ✅ 加 caller 的 Class<?> 类型与 SM 条件、clone 归属、ClassLoaderValue 与 JDK 8 差异、checkProxyAccess、② 段实测与 getProxyClass 废弃边界 10

**5. 生成类的方法体与 `UndeclaredThrowableException` 是怎么来的？【P6】**
- 高分回答：`ProxyGenerator` 为每个接口方法生成形如 `try { return (ReturnType) super.h.invoke(this, mN, new Object[]{...}); } catch (RuntimeException | Error e) { throw e; } catch (Throwable t) { throw new UndeclaredThrowableException(t); }` 的代码——`RuntimeException`/`Error` 原样抛，**接口未声明的受检异常**被包成 `UndeclaredThrowableException`（`RuntimeException` 子类）。所以"handler 抛了 `IOException`，调用方却看到 `UndeclaredThrowableException`"不是异常丢失，而是生成类按接口签名做的适配；若接口声明了 `throws IOException`，handler 抛它就原样透出。证据：⑥ 段 `Plain 未声明受检异常，handler 抛 IOException 时调用方抛=UndeclaredThrowableException`；示例中 `Greeter.hi` 声明 `throws IOException`、另设 `Plain.say` 不声明，正是为了让两者形成对照。边界：`UndeclaredThrowableException.getUndeclaredThrowable()` 可取出原始异常；`InvocationTargetException` 属于 `Method.invoke` 反射路径，别混；`ProxyGenerator` 在 JDK 9 后位于 `java.base` 的 `java.lang.reflect` 包内（非公开 API），源码坐标需带版本限定。
- 评分：❌ "handler 抛什么就传什么" 3 / ⭕ 未声明受检异常被包装 6 / ✅ 加生成类 catch 三层结构、⑥ 段对照实验、getUndeclaredThrowable 与 InvocationTargetException 边界 10

**6. `ServiceLoader` 内部迭代器、缓存与 `reload()`？【P7】**
- 高分回答：JDK 11 `javap -p java.util.ServiceLoader` 字段有 `service`/`serviceName`/`layer`/`loader`/`acc`、`lookupIterator1`/`lookupIterator2`（`Iterator<Provider<S>>`）、`instantiatedProviders`（`List<S>`，缓存已实例化对象）、`loadedProviders`（`List<Provider<S>>`，含模块路径分支加载的）、`loadedAllProviders`/`reloadCount`。`iterator()` 只在 `lookupIterator1 == null` 时调一次 `newLookupIterator()`，然后返回内部 `Iterator`（`ServiceLoader$3`），**走 `instantiatedProviders` 缓存 + `lookupIterator1`**（`next()` 为 `lookupIterator1.next().get()` 并把实例加入 `instantiatedProviders`，**完全不碰 `lookupIterator2`**）；`stream()` 是**另一条独立链**：`loadedAllProviders` 为真就直接返回 `loadedProviders.stream()`，否则惰性初始化 `lookupIterator2 = newLookupIterator()` 后用 `ProviderSpliterator` 从它取 `Provider`（**不调用 `.get()`**），缓存的是 `Provider<S>` 而非 `S`。所以两次迭代 `iterator().next()` 拿到**同一个实例**，而 `lookupIterator1`/`lookupIterator2` **各自调用一次 `newLookupIterator()`**。JDK 11 `javap -p -c` 显示 `newLookupIterator()` 是三选二：`layer != null` 时只返回 `LayerLookupIterator`；`layer == null`（常见 `load(Class[,loader])`）时**先 `ModuleServicesLookupIterator` 再 `LazyClassPathLookupIterator` 串联**（内部 `ServiceLoader$2`），分别对应模块路径 `provides/uses` 与类路径 `META-INF/services`。`reload()` 一并清空两条链：`instantiatedProviders`/`loadedProviders` 清缓存、`lookupIterator1/2` 置 null、`loadedAllProviders=false`、`reloadCount++`，下次迭代重新读配置并**创建新实例**；`findFirst()` 是 `stream().findFirst()` 的便捷形式，`Provider.type()` 给实现类的 `Class`、`Provider.get()` 才实例化（又一层懒加载）。
**源码节选 · `java.util.ServiceLoader` 字段与 `newLookupIterator` / `iterator` / `stream` / `reload`（OpenJDK 11u，按 `javap -p -c` 控制流精简摘录）**
```java
private final Class<S> service;
private final String serviceName;
private final ModuleLayer layer;
private final ClassLoader loader;
private Iterator<Provider<S>> lookupIterator1;
private final List<S> instantiatedProviders = new ArrayList<>();
private Iterator<Provider<S>> lookupIterator2;
private final List<Provider<S>> loadedProviders = new ArrayList<>();
private boolean loadedAllProviders;
private int reloadCount;

private Iterator<Provider<S>> newLookupIterator() {
    assert layer == null || loader == null;
    if (layer != null) {                    // load(ModuleLayer, Class) 入口
        return new LayerLookupIterator();
    } else {                                // 常见 load(Class[, loader]) 入口
        Iterator<Provider<S>> first  = new ModuleServicesLookupIterator();
        Iterator<Provider<S>> second = new LazyClassPathLookupIterator();
        return new Iterator<Provider<S>>() { /* 先 first 再 second，ServiceLoader$2 */ };
    }
}
public Iterator<S> iterator() {
    if (lookupIterator1 == null) lookupIterator1 = newLookupIterator();
    return new Iterator<S>() { /* instantiatedProviders -> lookupIterator1，ServiceLoader$3；next() 取 Provider.get() */ };
}
public Stream<Provider<S>> stream() {
    if (loadedAllProviders) return loadedProviders.stream();
    if (lookupIterator2 == null) lookupIterator2 = newLookupIterator();
    return StreamSupport.stream(new ProviderSpliterator(lookupIterator2), false);
}
public void reload() {   // 两条链一并清空
    lookupIterator1 = null; instantiatedProviders.clear();
    lookupIterator2 = null; loadedProviders.clear();
    loadedAllProviders = false; reloadCount++;
}
```
- 证据：⑧ 段 `两次迭代首个实例是同一个=true / 类型=Alpha`、`stream() 的 Provider.type=[Alpha, Beta] / findFirst 非空=true`、`reload 后新实例=true / 仍可发现=2`；`javap -p -c java.util.ServiceLoader` 的 `newLookupIterator` 指令序列（`layer` 非空 new `LayerLookupIterator`，否则 new `ModuleServicesLookupIterator` + new `LazyClassPathLookupIterator` + new `ServiceLoader$2`）与 `iterator` 的 `lookupIterator1`、`stream` 的 `loadedAllProviders`/`lookupIterator2`/`ProviderSpliterator`、`reload` 的四个字段复位指令可直接核对。边界：缓存是**按 ServiceLoader 实例**的，两个 `load()` 调用各缓存各的；`ServiceConfigurationError` 在迭代中抛出（⑩ 段），`call` 必须捕获 `Throwable`；`stream()` 是 JDK 9 新增、类路径分支的实现名来自 `META-INF/services`，不扫描类路径下所有类。
- 评分：❌ "每次迭代都 new 一个实现类" 3 / ⭕ 懒加载 + 实例缓存 6 / ✅ 加两条独立查找链（iterator 取 S、stream 取 Provider）与 reload 双清、三类 LookupIterator 的 `layer` 分流、节选坐标、⑧ 段三实测与版本边界 10

**7. TCCL 为什么能"破坏双亲委派"，JDBC 4.0 是怎么用它的？【P7】**
- 高分回答：双亲委派是**子加载器先委托父加载器**，方向自下而上；而 SPI 的接口（如 `java.sql.Driver`）由 Bootstrap/Platform 加载器定义，实现（厂商驱动 jar）只在应用类加载器可见——父加载器**看不见子加载器的类**，所以 `ServiceLoader.load(Class)` 默认改用**线程上下文类加载器 TCCL**（`Thread.currentThread().getContextClassLoader()`），让"父加载器定义的代码"反过来借 TCCL 去加载子加载器的实现，方向自上而下，这就是"破坏双亲委派"的经典实例。JDBC 4.0 起 `DriverManager` 的静态初始化用 `ServiceLoader.load(Driver.class)` 自动发现驱动，不再需要 `Class.forName("com.mysql.jdbc.Driver")`。证据：⑨ 段 `app loader 直接 load 发现数=0` → `设置 TCCL 后 load 发现=[Alpha, Beta]`（示例自包含创建配置目录与 `URLClassLoader`，并把 TCCL 在 `finally` 中恢复）；⑫ 段台账 `JDBC 4.0 起 DriverManager 用 ServiceLoader 自动发现驱动`。边界：`ServiceLoader.load(S, loader)` 的**显式 loader 重载**不走 TCCL，⑦ 段就是用它；TCCL 只是"线程级约定"，不是 JVM 强制的委派规则，框架（Tomcat、Spring、JNDI）也会设置它；`loadInstalled()` 用平台类加载器，是另一条路径。
- 评分：❌ "SPI 是靠反射扫描 classpath" 3 / ⭕ 方向反转 + JDBC 实例 6 / ✅ 加显式 loader 重载、⑨ 段自包含实测、TCCL 属约定与 loadInstalled 边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. JDK 9 模块路径下 ServiceLoader 走哪条分支？【P7】**
- 高分回答：JEP 261（JDK 9）把 SPI 发现拆成三类查找迭代器：**`LazyClassPathLookupIterator`** 读类路径 `META-INF/services`；**`ModuleServicesLookupIterator`** 从 `ServicesCatalog`（`module-info.java` 的 `provides <S> with <Impl>`）取命名模块里的提供者；**`LayerLookupIterator`** 只用于 `load(ModuleLayer, Class)` 指定的层。`newLookupIterator()` 按 **`layer != null`** 分流：`layer != null` 只走 `LayerLookupIterator`，`layer == null`（常见 `load(Class[,loader])`）则**模块目录在前、类路径配置在后**串联（见第 6 题节选与 `javap -p -c` 指令）。公开的模块层入口是 **`load(ModuleLayer, Class)`**，另有 `loadInstalled(Class)` 用平台类加载器；**JDK 11 没有公开的 `load(Module, Class)`**，`javap java.util.ServiceLoader` 只列 `load(Class)`/`load(Class,ClassLoader)`/`load(ModuleLayer,Class)`/`loadInstalled(Class)` 与包级私有的 `load(Class,ClassLoader,Module)`。JDK 9 还允许实现类提供 `public static provider()` 静态工厂方法（`findStaticProviderMethod`），此时不需要 public 无参构造；`checkCaller` 校验调用者模块是否 `uses` 了服务。证据：`javap -p -c java.util.ServiceLoader` 的 `newLookupIterator` 三个 `new` 指令、`javap java.util.ServiceLoader` 的四个公开 `load` 重载；⑫ 段台账 `JDK 9 JEP 261 加 module provides/uses，同版本补齐 stream()/findFirst()`。边界：`uses` 缺失时 `checkCaller` 抛 `ServiceConfigurationError`；**同一实现同时被类路径配置与模块声明提供时可能被发现两次**（去重责任在调用方）；`provides/uses` 是 JPMS 概念（《JPMS 模块系统》指南），不要求实现类导出包给消费者，只要求服务类型可访问。
- 评分：❌ "JDK 9 后 SPI 只读 module-info" 3 / ⭕ 两条分支 + provides/uses 6 / ✅ 加三类 LookupIterator 与 layer 分流、ServicesCatalog/provider()/checkCaller、javap 坐标与重复发现边界 10

**9. 代理类在模块系统里属于哪个包/模块？【P7】**
- 高分回答：JDK 9 起代理类不再一律放 `com.sun.proxy`：若**所有接口都在未命名模块**（classpath 上的普通 jar），仍用 `com.sun.proxy.$ProxyN`（JDK 11 `PROXY_PACKAGE_PREFIX="com.sun.proxy"`）；若接口位于**命名模块且包不导出**，JDK 会为代理类创建**动态模块**（`jdk.proxy1`、`jdk.proxy2`…），把代理类定义在其中，并对需要的包做 `addExports`/`addReads`，这样代理类既能实现非公开接口又不破坏强封装。`getLoader(Module)` 与 `checkProxyAccess` 负责选加载器与可访问性校验。证据：① 段 `类名=com.sun.proxy.$Proxy0`，且本地 `Probe` 实测 `module=unnamed module`（接口由 app loader 定义）；`javap -p -constants java.lang.reflect.Proxy` 的 `PROXY_PACKAGE_PREFIX`/`getLoader(Module)`/`checkProxyAccess`，以及 `javap -p -c 'java.lang.reflect.Proxy$ProxyBuilder'` 的 `lambda$getDynamicModule$1` 指令（`String jdk.proxy` + `AtomicInteger.incrementAndGet` + `String com.sun.proxy.`）；⑫ 段台账 `命名模块下动态模块名 jdk.proxyN、包名 com.sun.proxy.jdk.proxyN（JDK 9+）`。边界：**别把 `com.sun.proxy.$Proxy0` 当成跨版本常量**，版本/模块不同就变；**`jdk.proxyN` 是动态模块名、不是包名**——JDK 11 `javap -p -c 'java.lang.reflect.Proxy$ProxyBuilder'` 的 `lambda$getDynamicModule$1` 实测 `mn = "jdk.proxy" + counter.incrementAndGet()`、`pn = "com.sun.proxy." + mn`，即模块 `jdk.proxy1` 下的包 `com.sun.proxy.jdk.proxy1`；而 `defineProxyClass` 里对命名模块的非导出接口走 `com.sun.proxy.<模块名>` 分支；JEP 261 的强封装与 JEP 396（JDK 16）/JEP 403（JDK 17）的收紧影响的是 `setAccessible`，不是代理类生成（《反射》指南第 18 题）。
- 评分：❌ "代理类名永远是 com.sun.proxy.$Proxy0" 3 / ⭕ 未命名/命名模块两条路径 6 / ✅ 加动态模块 jdk.proxyN 与包 com.sun.proxy.jdk.proxyN、addExports、① 段实测、javap 坐标与强封装边界 10

**10. JDK 代理、CGLIB/ByteBuddy、反射、MethodHandle 怎么划界？【P7】**
- 高分回答：四条边界。**JDK 代理**：运行期生成 `implements 接口` 的 `$Proxy`，调用统一走 `InvocationHandler.invoke`（一次反射 Method 参数 + handler 逻辑），只能代理接口。**CGLIB/ByteBuddy**：生成**目标类的子类**并覆盖方法（字节码增强），能代理类、不能代理 final 类/方法，走 `MethodInterceptor`/`FastClass` 一类机制；Spring AOP 默认对接口用 JDK 代理、无接口时切 CGLIB。**反射 `Method.invoke`**：不生成类，按 `Method` 对象分派，异常包 `InvocationTargetException`，inflation 阈值 15 次后生成 accessor（《反射》指南第 5、8 题）。**MethodHandle/invokedynamic**：`java.lang.invoke` 下的**签名多态**调用，Lambda 与字符串拼接（JEP 280）用它，与代理不是一套（《Lambda / Stream》第 8 题）。证据：①⑤⑥ 段实测；`javap -p java.lang.reflect.Proxy` 的 `protected InvocationHandler h`；⑫ 段台账。边界：**JIT/逃逸分析不参与代理生成**（全表标注 "#35 JIT 无关"）；`ProxyGenerator` 不是公开 API；CGLIB 在 JDK 17+ 强封装下可能需要 `--add-opens`，与 JDK 代理的动态模块方案是两回事。
- 评分：❌ "CGLIB 就是 JDK 代理的封装" 3 / ⭕ JDK 代理 vs 子类增强 6 / ✅ 四条边界齐 + 异常包装/签名多态之别、①⑤⑥⑫ 段证据与 JIT/强封装边界 10

**11. 源码坐标串讲：`Proxy` 与 `ServiceLoader` 各自的"缓存 + 访问控制"？【P7】**
- 高分回答：两个类都把"运行期扩展点"的代价收敛在**缓存 + 权限校验**上。`Proxy` 侧：`proxyCache`（`ClassLoaderValue<Constructor<?>>`）避免重复生成类，`checkProxyAccess`/`checkNewProxyPermission` 处理非 public 接口的同包约束与模块导出，`getLoader(Module)` 选加载器，`protected InvocationHandler h` 是生成类唯一的构造参数。`ServiceLoader` 侧：`instantiatedProviders`/`loadedProviders` 缓存实例与 Provider，`lookupIterator1/2` 分别是两条独立查找链的迭代器（各自 `newLookupIterator()`，三类 LookupIterator 按 `layer` 分流），`checkCaller` 校验调用者模块的 `uses`，`acc`（`AccessControlContext`）在 JDK 11 保留、`findStaticProviderMethod`/`getConstructor` 决定实例化路径。因为一个把"调用"延后、一个把"实现"延后，两者都必须在**首次使用时才付出查找/生成成本**并缓存结果。证据：`javap -p -constants java.lang.reflect.Proxy` 与 `javap -p java.util.ServiceLoader` 的全部字段清单；②⑧ 段缓存实测。边界：两个缓存的**作用域不同**——代理类按 loader+接口集合全局共享，ServiceLoader 缓存按实例；`reload()` 清的是 ServiceLoader 两条链的全部缓存，`Proxy` 没有对应的公开清缓存 API。
- 评分：❌ "两者都靠 ConcurrentHashMap 缓存" 3 / ⭕ 各自缓存字段与校验 6 / ✅ 加四组源码坐标、作用域差异、②⑧ 段实测与无清缓存 API 边界 10

### 第四层：实战应用【照妖镜区】

**12. 框架里代理与 SPI 分别落在哪些层？【P6】**
- 高分回答：**代理**：Spring AOP 的 `JdkDynamicAopProxy`/`CglibAopProxy`（接口优先 JDK 代理）、MyBatis Mapper 接口用 JDK 动态代理把方法调用转成 SQL、RPC 框架（Dubbo/gRPC stub）用代理屏蔽网络细节、声明式事务/`@Transactional` 与 `@FeignClient` 都靠代理拦截。**SPI**：JDBC 4.0 驱动自动发现、`java.util.spi.ToolProvider`（⑪ 段实测存在）、`java.nio.charset.spi.CharsetProvider`、JCA/JCE 的 Provider SPI（全表 #51 标注与 #58 同源）、日志门面与序列化框架的扩展点。因为代理适合"在调用前后加一层"，SPI 适合"在部署期换一个实现"，两者是**正交的扩展维度**。证据：⑦⑨⑪⑫ 段；⑤ 段说明 JDK 代理的硬边界。边界：Spring 的 `@Configuration` 增强、CGLIB 的 `Enhancer` 属于字节码增强；框架自己的 `spring.factories`/`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` **不是 JDK SPI**，只是借用了同样"配置文件 + 类名"的思路；Dubbo SPI 是自定义扩展点、不是 `java.util.ServiceLoader`。
- 评分：❌ "Spring 的自动配置就是 JDK SPI" 3 / ⭕ 代理层与 SPI 层各两例 6 / ✅ 加正交维度、⑪⑫ 段证据与框架自定义扩展点边界 10

**13. `ServiceConfigurationError` 与 SPI 配置治理怎么做？【P6】**
- 高分回答：配置问题的统一出口是 `ServiceConfigurationError`（**Error**），典型四类：配置里的类 `Class.forName` 失败（⑩ 段 `no.such.ProviderImpl`）、实现类不是服务接口的子类型、没有 public 无参构造（且 JDK 9 模块路径下没有 `provider()` 静态工厂）、配置文件 IO/编码/格式错误。治理上：① 启动时**预热**一次 `ServiceLoader.stream().forEach(p -> p.get())`，把运行期才炸的错误提前到启动期；② 迭代时捕获 `ServiceConfigurationError` 并记录**配置文件 URL + 行号**（`fail(Class<?>, URL, int, String)` 的重载正为此；`javap -p` 的三个 fail 重载是 `fail(Class,String,Throwable)`/`fail(Class,String)`/`fail(Class,URL,int,String)`，不存在 `(Class,URL,int,Throwable)`）；③ 实现类显式声明 `public` 无参构造并做契约测试；④ `reload()` 只在配置确实变化时调用，避免丢缓存、重复实例化；⑤ 模块路径下补齐 `uses`/`provides`。证据：⑩ 段实测、⑥ 段节选里的 `reloadCount`/`loadedProviders`、`javap -p java.util.ServiceLoader` 的三个 `fail` 重载；⑧ 段 `reload 后新实例=true`。边界：`ServiceConfigurationError` 不是 `Exception`，`catch (Exception)` 接不住——示例 `call` 用 `catch (Throwable)`；错误里带的是服务名与原因字符串，**不保证有行号**（类路径分支没有 URL/行号重载）；`stream()` 的 `Provider.type()` 不实例化，只有 `get()` 才可能抛构造错误。
- 评分：❌ "try/catch Exception 就能兜住" 3 / ⭕ 四类成因 + 启动预热 6 / ✅ 加 fail 重载、⑩/⑧ 段实测、reload 代价与 Error 边界 10

**14. 线上"代理类膨胀 / handler 递归 / SPI 找不到实现"怎么排查？【P7】**
- 高分回答：三条线。**代理类膨胀**：`ProxyGenerator` 生成的类会占 Metaspace，接口组合多、反复换 ClassLoader 会让 `$ProxyN` 持续增长；看 Metaspace 用量与 `jcmd VM.classloader_stats`/类直方图，判断是不是缓存未复用（② 段的 `proxyCache` 是按 loader+接口集合的，频繁新建 loader 就白费）或热部署泄漏（《运行时内存区域与 OOM 调优》第 4、10 题）。**handler 递归**：handler 里对 `proxy` 调同名方法会无限 `invoke` → `StackOverflowError`，栈里全是 `$ProxyN.method` 与 `InvocationHandler.invoke` 交替；正确做法是把目标对象单独持有、只对目标调方法（第 2 题）。**SPI 找不到实现**：先确认配置文件路径是 `META-INF/services/<接口 binary name>`（⑦ 段），再确认 `ServiceLoader.load` 用的是哪个 loader（⑦ 显式 vs ⑨ TCCL），再看 JDK 9+ 是否该走 `provides`/`uses` 或 `loadInstalled()`，最后看是否被 `ServiceConfigurationError` 掩盖。证据：⑦⑨⑩ 段三段实测；`javap -p` 的 `proxyCache`/`newLookupIterator`/`checkCaller`。边界：`jstack` 看不到虚拟线程，要用 `jcmd Thread.dump_to_file`；`setAccessible` 在 JDK 16（JEP 396）后受强封装约束，**别把"加 --add-opens"当成 SPI 找不到实现的通用解法**（《反射》第 18 题）。
- 评分：❌ "加 --add-opens 就好" 3 / ⭕ 想到配置路径与 loader 6 / ✅ 三条线齐 + Metaspace/栈帧/类路径分支证据、②⑦⑨⑩ 段回指与强封装边界 10

**15.【综合代码题】读 `ProxySpiDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.io.*;
import java.lang.reflect.*;
import java.net.URL;
import java.net.URLClassLoader;
import java.nio.file.*;
import java.util.*;
import java.util.concurrent.atomic.*;
import java.util.concurrent.Callable;
import java.util.spi.ToolProvider;
import java.util.stream.*;

/** JDK 动态代理与 SPI / ServiceLoader 综合演示；JDK 11 编译运行。
 *  SPI 配置文件与实现类均由本示例自包含创建，无需外部依赖；输出全部确定性。 */
public class ProxySpiDemo {

    /** SPI 三要素之一：服务接口。 */
    public interface SpiService { String name(); }

    /** SPI 三要素之二：实现类，必须 public 且有无参构造（ServiceLoader 用 Class.forName + 无参构造）。 */
    public static class Alpha implements SpiService {
        public Alpha() {}
        @Override public String name() { return "Alpha"; }
    }
    public static class Beta implements SpiService {
        public Beta() {}
        @Override public String name() { return "Beta"; }
    }

    public interface Greeter { String hi(String who) throws IOException; }
    /** 不声明受检异常的接口，用于 ⑥ 段验证 UndeclaredThrowableException。 */
    public interface Plain { String say(String who); }

    static String call(Callable<?> c) {
        try { c.call(); return "无异常"; }
        catch (Throwable e) { return e.getClass().getSimpleName(); }
    }

    /** 自包含地写出 META-INF/services 配置文件，返回指向该目录的 URLClassLoader。 */
    static URLClassLoader spiLoader(String dir, String... implBinaryNames) throws Exception {
        Path root = Paths.get(dir);
        Path svc = root.resolve("META-INF").resolve("services");
        Files.createDirectories(svc);
        Files.write(svc.resolve(SpiService.class.getName()), Arrays.asList(implBinaryNames));
        return new URLClassLoader(new URL[]{root.toUri().toURL()}, ProxySpiDemo.class.getClassLoader());
    }

    static List<String> names(ServiceLoader<SpiService> sl) {
        List<String> out = new ArrayList<>();
        for (SpiService s : sl) out.add(s.name());
        Collections.sort(out);
        return out;
    }

    public static void main(String[] args) throws Exception {
        // ① 代理类的结构
        InvocationHandler h = (proxy, method, a) -> "H:" + method.getName();
        Object p = Proxy.newProxyInstance(ProxySpiDemo.class.getClassLoader(),
                new Class<?>[]{Greeter.class}, h);
        Class<?> pc = p.getClass();
        System.out.println("① 类名=" + pc.getName() + " / isProxyClass=" + Proxy.isProxyClass(pc)
                + " / final=" + Modifier.isFinal(pc.getModifiers()) + " / 父类=" + pc.getSuperclass().getName());
        System.out.println("① 接口数=" + pc.getInterfaces().length + " / 首个接口=" + pc.getInterfaces()[0].getSimpleName()
                + " / getInvocationHandler 非空=" + (Proxy.getInvocationHandler(p) != null));

        // ② 代理类缓存：同一 loader + 同一组接口得到同一个 Class
        Object p2 = Proxy.newProxyInstance(ProxySpiDemo.class.getClassLoader(),
                new Class<?>[]{Greeter.class}, (x, m, a) -> null);
        System.out.println("② 同 loader+接口复用同一代理类=" + (p2.getClass() == pc)
                + "（JDK 11 用 ClassLoaderValue<Constructor<?>> proxyCache 缓存）");

        // ③ InvocationHandler 三参数与 Method 归属
        AtomicReference<String> handlerMethod = new AtomicReference<>("无");
        Greeter g = (Greeter) Proxy.newProxyInstance(ProxySpiDemo.class.getClassLoader(),
                new Class<?>[]{Greeter.class}, (proxy, method, a) -> {
                    handlerMethod.set(method.getName() + "@" + method.getDeclaringClass().getSimpleName());
                    return "hi " + a[0];
                });
        System.out.println("③ 调用 hi(\"X\")=" + g.hi("X")
                + " / handler 收到=" + handlerMethod.get() + "（Method 来自接口而非代理类）");

        // ④ Object 三方法也转发给 handler
        AtomicReference<String> objMethod = new AtomicReference<>("无");
        Object op = Proxy.newProxyInstance(ProxySpiDemo.class.getClassLoader(),
                new Class<?>[]{Greeter.class}, (proxy, method, a) -> {
                    objMethod.set(method.getName() + "@" + method.getDeclaringClass().getSimpleName());
                    if (method.getName().equals("hashCode")) return 42;
                    if (method.getName().equals("toString")) return "PROXY-STR";
                    return null;
                });
        System.out.println("④ toString()=" + op.toString() + " / hashCode()=" + op.hashCode()
                + " / handler 收到=" + objMethod.get() + "（Object 的三个方法都转发）");

        // ⑤ 只能代理接口
        System.out.println("⑤ 传具体类 String.class 抛="
                + call(() -> Proxy.newProxyInstance(ProxySpiDemo.class.getClassLoader(),
                        new Class<?>[]{String.class}, h)));

        // ⑥ 接口未声明的受检异常被包装
        Object bad = Proxy.newProxyInstance(ProxySpiDemo.class.getClassLoader(),
                new Class<?>[]{Plain.class}, (proxy, method, a) -> { throw new IOException("boom"); });
        System.out.println("⑥ Plain 未声明受检异常，handler 抛 IOException 时调用方抛="
                + call(() -> ((Plain) bad).say("X")));

        // ⑦ SPI 三要素：接口 + 实现 + META-INF/services 配置（本例自包含创建）
        URLClassLoader loader = spiLoader("_verify/spi_svc",
                Alpha.class.getName(), Beta.class.getName());
        ServiceLoader<SpiService> sl = ServiceLoader.load(SpiService.class, loader);
        System.out.println("⑦ 配置路径=META-INF/services/" + SpiService.class.getName()
                + " / 发现实现=" + names(sl));

        // ⑧ 懒加载与缓存：两次迭代拿到同一实例
        SpiService first1 = sl.iterator().next();
        SpiService first2 = sl.iterator().next();
        System.out.println("⑧ 两次迭代首个实例是同一个=" + (first1 == first2)
                + " / 类型=" + first1.getClass().getSimpleName() + "（instantiatedProviders 缓存）");
        List<String> streamTypes = new ArrayList<>();
        sl.stream().forEach(pr -> streamTypes.add(pr.type().getSimpleName()));
        Collections.sort(streamTypes);
        System.out.println("⑧ stream() 的 Provider.type=" + streamTypes
                + " / findFirst 非空=" + sl.findFirst().isPresent());
        sl.reload();
        System.out.println("⑧ reload 后新实例=" + (sl.iterator().next() != first1)
                + " / 仍可发现=" + names(sl).size());

        // ⑨ TCCL 与双亲委派的冲突（SPI 由父加载器定义、实现由子加载器可见）
        ClassLoader old = Thread.currentThread().getContextClassLoader();
        ServiceLoader<SpiService> byApp = ServiceLoader.load(SpiService.class);
        System.out.println("⑨ app loader 直接 load 发现数=" + names(byApp).size());
        Thread.currentThread().setContextClassLoader(loader);
        try {
            ServiceLoader<SpiService> byTccl = ServiceLoader.load(SpiService.class);
            System.out.println("⑨ 设置 TCCL 后 load 发现=" + names(byTccl)
                    + " / 与双亲委派方向相反=true（文本结论）");
        } finally { Thread.currentThread().setContextClassLoader(old); }

        // ⑩ 配置错误
        URLClassLoader badLoader = spiLoader("_verify/spi_bad", "no.such.ProviderImpl");
        ServiceLoader<SpiService> broken = ServiceLoader.load(SpiService.class, badLoader);
        System.out.println("⑩ 配置里写不存在的实现类名，迭代抛="
                + call(() -> names(broken)));

        // ⑪ JDK 自带 SPI：java.util.spi.ToolProvider（JDK 9+）
        ServiceLoader<ToolProvider> tools = ServiceLoader.load(ToolProvider.class);
        System.out.println("⑪ JDK 内置 ToolProvider SPI 存在=" + (tools.stream().count() > 0)
                + " / findFirst 非空=" + tools.findFirst().isPresent()
                + "（只断言存在，不打印随 JDK 版本变化的数量）");

        // ⑫ 版本与联动台账（口径文本，非运行时探测）
        System.out.println("⑫ Proxy @since 1.3；ServiceLoader @since 1.6；JDK 9 JEP 261 加 module provides/uses，同版本补齐 ServiceLoader.stream()/findFirst()");
        System.out.println("⑫ JDBC 4.0 起 DriverManager 用 ServiceLoader 自动发现驱动，是 TCCL 破坏双亲委派的经典实例");
        System.out.println("⑫ JDK 代理只能代理接口；CGLIB/ByteBuddy 走子类字节码增强，与 JDK 代理不是同一机制");
        System.out.println("⑫ 命名模块下动态模块名 jdk.proxyN、包名 com.sun.proxy.jdk.proxyN（JDK 9+），本例接口在未命名模块故为 com.sun.proxy.$Proxy0");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① 类名=com.sun.proxy.$Proxy0 / isProxyClass=true / final=true / 父类=java.lang.reflect.Proxy
① 接口数=1 / 首个接口=Greeter / getInvocationHandler 非空=true
② 同 loader+接口复用同一代理类=true（JDK 11 用 ClassLoaderValue<Constructor<?>> proxyCache 缓存）
③ 调用 hi("X")=hi X / handler 收到=hi@Greeter（Method 来自接口而非代理类）
④ toString()=PROXY-STR / hashCode()=42 / handler 收到=hashCode@Object（Object 的三个方法都转发）
⑤ 传具体类 String.class 抛=IllegalArgumentException
⑥ Plain 未声明受检异常，handler 抛 IOException 时调用方抛=UndeclaredThrowableException
⑦ 配置路径=META-INF/services/ProxySpiDemo$SpiService / 发现实现=[Alpha, Beta]
⑧ 两次迭代首个实例是同一个=true / 类型=Alpha（instantiatedProviders 缓存）
⑧ stream() 的 Provider.type=[Alpha, Beta] / findFirst 非空=true
⑧ reload 后新实例=true / 仍可发现=2
⑨ app loader 直接 load 发现数=0
⑨ 设置 TCCL 后 load 发现=[Alpha, Beta] / 与双亲委派方向相反=true（文本结论）
⑩ 配置里写不存在的实现类名，迭代抛=ServiceConfigurationError
⑪ JDK 内置 ToolProvider SPI 存在=true / findFirst 非空=true（只断言存在，不打印随 JDK 版本变化的数量）
⑫ Proxy @since 1.3；ServiceLoader @since 1.6；JDK 9 JEP 261 加 module provides/uses，同版本补齐 ServiceLoader.stream()/findFirst()
⑫ JDBC 4.0 起 DriverManager 用 ServiceLoader 自动发现驱动，是 TCCL 破坏双亲委派的经典实例
⑫ JDK 代理只能代理接口；CGLIB/ByteBuddy 走子类字节码增强，与 JDK 代理不是同一机制
⑫ 命名模块下动态模块名 jdk.proxyN、包名 com.sun.proxy.jdk.proxyN（JDK 9+），本例接口在未命名模块故为 com.sun.proxy.$Proxy0
```

六问与归因：
① ① 段 `final=true / 父类=java.lang.reflect.Proxy` 与 ⑤ 段 `IllegalArgumentException` 连起来说明什么？→ 生成类继承 `Proxy` 且 final，Java 单继承决定 JDK 代理只能实现接口（第 1、4 题）。
② ② 段 `同 loader+接口复用同一代理类=true` 与 ⑧ 段 `两次迭代首个实例是同一个=true` 二者是同一种缓存吗？→ 不是：前者是 `Proxy.proxyCache`（`ClassLoaderValue<Constructor<?>>`，按 loader+接口集合全局共享、生成的是 Class），后者是 `ServiceLoader.instantiatedProviders`（按 ServiceLoader 实例缓存已实例化对象）；`reload()` 同时清空两条链（`instantiatedProviders`/`lookupIterator1` 与 `loadedProviders`/`lookupIterator2`），且 `newLookupIterator()` 的三类查找迭代器按 `layer` 分流（第 4、6、8、11 题）。
③ ③ 段 `handler 收到=hi@Greeter`、④ 段 `hashCode@Object`、⑥ 段 `UndeclaredThrowableException` 三段分别验证了什么？→ Method 来自接口/Object 而非代理类、Object 三方法转发、生成类对未声明受检异常的包装（第 2、5 题）。
④ ⑦ 段配置文件名为什么是 `ProxySpiDemo$SpiService`，⑨ 段 `app loader 直接 load 发现数=0` 又为什么？→ 嵌套接口的 binary name 用 `$`；`load(Class)` 默认取 TCCL，示例在 `finally` 里恢复原 TCCL，两相对照才是"破坏双亲委派"的可复现证据（第 3、7 题）。
⑤ ⑧ 段 `reload 后新实例=true / 仍可发现=2` 与 ⑩ 段 `ServiceConfigurationError` 为什么用 `catch (Throwable)`？→ reload 清缓存并重新读配置；`ServiceConfigurationError` 是 `Error` 不是 `Exception`，`catch (Exception)` 接不住（第 3、6、13 题）。
⑥ ⑪ 段 `ToolProvider SPI 存在=true` 与 ⑫ 段四行台账，哪些是运行时实测、哪些是 `javap`/口径台账？→ ①~⑪ 是实测（SPI 配置与实现类由示例自包含创建），⑫ 是版本与联动台账；示例只断言"存在"不打印随 JDK 版本变化的数量（第 8、17 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ①②⑥ 6 / ✅ 六问全通 + ② 的两种缓存划界 + ④ 的 TCCL 对照设计 + ⑥ 的实测/台账分野 10

**16. 代理 / SPI / 反射 / 字节码增强的选型矩阵？【P6】**
- 高分回答：按"要延后什么"四维切。**要在调用前后加逻辑且目标有接口** → JDK 动态代理（零依赖、JDK 自带、只能接口）；**目标无接口或要改类行为** → CGLIB/ByteBuddy 子类增强（注意 final 与 JDK 17+ 强封装）；**要运行期读/改已有成员** → 反射 `Method`/`Field`（`setAccessible` 受模块约束，《反射》第 18 题）；**要部署期替换实现** → JDK SPI / `ServiceLoader`（配置 + 类加载器，模块路径可用 `provides`/`uses`）；**要极高性能的方法句柄/语言级动态调用** → `MethodHandle`/`invokedynamic`（Lambda、JEP 280 字符串拼接）。证据：①⑤⑦⑨⑪⑫ 段分别给这些维度提供实测或台账；⑩ 段是边界总表。边界：Spring Boot 的自动配置、Dubbo SPI、SLF4J 绑定都不是 `java.util.ServiceLoader`；`JIT`/逃逸分析不参与这些生成与发现流程（全表标注 "#35 JIT 无关"）。
- 评分：❌ "一律用反射" 3 / ⭕ 三到四类 6 / ✅ 五类齐 + 四维切分 + 实测回指与框架自定义扩展点边界 10

### 第五层：开放深潜【P7+ 区分度】

**17. 动态代理与 SPI 的版本演进线怎么讲清楚？【P7】**
- 高分回答：**JDK 1.3** 引入 `java.lang.reflect.Proxy` 与 `InvocationHandler`（`@since 1.3`，JEP 流程尚未覆盖这批改动）；**JDK 6（Java SE 6 平台、无专属 JEP 编号）**引入 `java.util.ServiceLoader`（`@since 1.6`），把此前散在 `sun.misc.Service` 与各方私有机制里的 SPI 统一（**JSR 269 是注解处理 API，与 ServiceLoader 无关**）；**JDBC 4.0（JDK 6 时代）** 起 `DriverManager` 用 `ServiceLoader` 自动发现驱动，不再 `Class.forName`；**JDK 9 / JEP 261** 模块化：`provides`/`uses` 走 `ServicesCatalog`、`ModuleLayer` 与三类 LookupIterator，`Proxy` 换成 `ClassLoaderValue` 缓存与动态模块 `jdk.proxyN`，`getProxyClass` 被 deprecated；**同版本但不属于 JEP 261** 的 API 补齐是 `ServiceLoader.stream()`/`findFirst()`（与《Lambda / Stream》第 17 题里 `ofNullable` 不属于 JEP 280 是同类归属陷阱）；**JDK 16（JEP 396）/17（JEP 403）** 强封装收紧影响的是 `setAccessible`、不是代理生成。证据：⑫ 段台账 + `javap -p -constants java.lang.reflect.Proxy` 的 `PROXY_PACKAGE_PREFIX`/`proxyCache` + `javap -p java.util.ServiceLoader` 的 `layer`/`stream`/`findStaticProviderMethod`。边界：别把 JEP 154（撤回的愚人节 JEP）、JEP 266（JDK 9 `CompletableFuture` 扩充）或 JSR 269（注解处理）混进来；**`com.sun.proxy.$Proxy0` 只在 JDK 11 且接口位于未命名模块时成立**，给实现细节必须带版本与模块限定；《Java21 新特性》指南的版本线与此互不覆盖。
- 评分：❌ "JDK 8 才有 ServiceLoader" 3 / ⭕ 1.3/1.6/9 三节点 6 / ✅ 加 JDBC 4.0、JEP 261 四项变化、javap 坐标与类名版本限定边界 10

**18. JPMS 下 SPI 的 `provides`/`uses` 怎么与 `ServiceLoader` 对齐？【P7】**
- 高分回答：模块声明 `module m { uses S; provides S with Impl; }` 中，`uses` 让 `checkCaller` 允许该模块调用 `ServiceLoader.load(S.class)`，`provides` 把实现登记进 `ServicesCatalog` 供 `ModuleServicesLookupIterator` 找到；`ServiceLoader.load(ModuleLayer, Class)` 从指定 layer 查（`layer != null` → `LayerLookupIterator`），`load(Class, ClassLoader)` 与 `load(Class)` 的 `layer == null`，走**模块目录 + 类路径配置串联**的分支（`ModuleServicesLookupIterator` → `LazyClassPathLookupIterator`）；**JDK 11 没有公开的 `load(Module, Class)` 重载**（`javap java.util.ServiceLoader` 可核）。JDK 9 还允许实现类提供 `public static provider()` 返回实例（`findStaticProviderMethod`），此时不必暴露 public 无参构造；否则 `getConstructor` 要求 public 无参构造。证据：`javap -p -c java.util.ServiceLoader` 的 `newLookupIterator` 分流指令、`javap java.util.ServiceLoader` 的四个公开 `load` 重载，以及 `checkCaller` 里的 `Module.canUse` 调用；⑫ 段台账 `JDK 9 JEP 261 加 module provides/uses，同版本补齐 stream()/findFirst()`。边界：`provides` 的实现类**不必 exports 其包**给消费者（服务类型可访问即可）；类路径与模块路径同时提供时可能重复发现；JEP 396/403 的 `--add-opens` 与 `opens` 解决的是**反射访问**，不是 SPI 发现（《JPMS 模块系统》与《反射》两份指南同源）。
- 评分：❌ "provides 就等价于配置文件" 3 / ⭕ uses/provides + 两条分支 6 / ✅ 加 ServicesCatalog/provider()/checkCaller、javap 坐标与 exports/add-opens 边界 10

**19. 动态代理与 SPI 和已有指南的联动主线怎么串？【P7】**
- 高分回答：至少八条。①《反射》：`Proxy` 同属 `java.lang.reflect`、`InvocationTargetException` vs `UndeclaredThrowableException`、inflation 与 `setAccessible` 强封装（JEP 396/403）；②《类加载与双亲委派》：TCCL 破坏委派、三类加载器、SPI 是经典反例；③《Java 泛型》与《多态》：接口方法签名与桥接、`invokevirtual`/`invokeinterface` 与运行期分派；④《Lambda / Stream》：`invokedynamic`/`LambdaMetafactory`/JEP 280 字符串拼接与代理是两套动态机制；⑤《JIT、逃逸分析与方法内联》：生成类与方法句柄的内联边界（全表标注 "#35 JIT 无关"指代理生成本身）；⑥《序列化》与《反射》：动态代理的序列化与 `$Proxy` 类结构、隐藏类；⑦《运行时内存区域与 OOM 调优》：代理类占 Metaspace、类加载器泄漏；⑧《JPMS 模块系统》与《Java21 新特性》：`provides`/`uses`、动态模块、JEP 261/396/403 版本线。边界：联动讲的是语义与实现依赖，不是"这些机制互相继承"。
- 评分：❌ 只能举一两个 3 / ⭕ 四到五条 6 / ✅ 八条齐 + 每条给具体机制 + 语义依赖边界 10

**20. 团队扩展点规约怎么写才不返工？【P7】**
- 高分回答：六条可落地：① 代理优先走接口，无接口时再评估 CGLIB/ByteBuddy 并写明 final 与强封装限制；② `InvocationHandler` 里不直接对 `proxy` 调同名方法，目标对象单独持有；③ 接口方法声明受检异常要与 handler 契约一致，避免 `UndeclaredThrowableException` 吞掉根因；④ SPI 实现必须 public + 无参构造（或模块路径下 `provider()`），配置文件名用接口 binary name；⑤ 启动期预热 `ServiceLoader` 并捕获 `ServiceConfigurationError`（`Throwable`），记录配置来源；⑥ 明确 `load(Class, loader)` 与 TCCL 的使用场合，容器/线程池里设置 TCCL 必须在 `finally` 恢复。证据：①⑤⑦⑧⑨⑩⑫ 段分别给这些规则提供实测或台账；第 14 题是违规后的典型症状。边界：规约是**一致性约定**，不是"JDK SPI 有缺陷"；框架自定义扩展点（`spring.factories`、Dubbo SPI）应在文档里与 `java.util.ServiceLoader` 明确区分，避免排障时走错路径。
- 评分：❌ "一律用 ServiceLoader" 3 / ⭕ 三四条规约 6 / ✅ 六条齐 + 实测回指 + handler 递归/TCCL 恢复与框架扩展点边界 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | $Proxy 结构与只能代理接口 | P5 |  |  |
| 一 | 2 | InvocationHandler 三参数与 Object 三方法 | P5 |  |  |
| 一 | 3 | SPI 三要素与 ServiceLoader 契约 | P5 |  |  |
| 二 | 4 | newProxyInstance 逐行与代理类缓存 | P6 |  |  |
| 二 | 5 | 生成类方法体与 UndeclaredThrowableException | P6 |  |  |
| 二 | 6 | ServiceLoader 内部迭代器与 reload | P7 |  |  |
| 二 | 7 | TCCL 破坏双亲委派与 JDBC 4.0 | P7 |  |  |
| 三 | 8 | JDK 9 模块路径分支 | P7 |  |  |
| 三 | 9 | 代理类包名与动态模块 | P7 |  |  |
| 三 | 10 | 代理/CGLIB/反射/MethodHandle 划界 | P7 |  |  |
| 三 | 11 | 两组"缓存+访问控制"源码坐标 | P7 |  |  |
| 四 | 12 | 框架里的代理层与 SPI 层 | P6 |  |  |
| 四 | 13 | ServiceConfigurationError 与配置治理 | P6 |  |  |
| 四 | 14 | 线上代理膨胀/递归/找不到实现排查 | P7 |  |  |
| 四 | 15 | 综合代码 ProxySpiDemo 六问 | P7 |  |  |
| 四 | 16 | 扩展机制选型矩阵 | P6 |  |  |
| 五 | 17 | 版本演进线（1.3/1.6/JEP 261） | P7 |  |  |
| 五 | 18 | JPMS provides/uses 对齐 | P7 |  |  |
| 五 | 19 | 八指南体系联动 | P7 |  |  |
| 五 | 20 | 团队扩展点规约 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 4 题（proxyCache 与构造器注入 h）、第 6 题（三类 LookupIterator 与缓存作用域）、第 7 题（TCCL 方向反转）、第 9 题（动态模块与类名版本限定）、第 15 题（六问 + 两种缓存划界）、第 17 题（版本坐标），这六组决定 P6 → P7+ 的分水岭。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| JDK 代理生成目标类的子类 | ❌ 生成 public final $ProxyN extends java.lang.reflect.Proxy implements 接口；单继承决定只能代理接口（⑤ 段 IllegalArgumentException） |
| 代理类名永远是 com.sun.proxy.$Proxy0 | ❌ 只对 JDK 11 且接口在未命名模块成立；命名模块下 JDK 9+ 用动态模块 jdk.proxyN，包名 com.sun.proxy.jdk.proxyN |
| InvocationHandler 的 method 来自代理类 | ❌ 来自接口或 Object；生成类用 static Method 字段 mN，③ 段 hi@Greeter、④ 段 hashCode@Object |
| Object 的所有方法都转发给 handler | ❌ 只有 hashCode/equals/toString；getClass 是 final 不转发 |
| handler 里对 proxy 调同名方法没问题 | ❌ 无限递归 → StackOverflowError；目标对象要单独持有 |
| handler 抛什么异常调用方就收到什么 | ❌ 接口未声明的受检异常被生成类包成 UndeclaredThrowableException（⑥ 段实测）；getUndeclaredThrowable() 取根因 |
| UndeclaredThrowableException 就是 InvocationTargetException | ❌ 前者属代理生成类，后者属反射 Method.invoke，两套路径 |
| 每次 newProxyInstance 都生成新代理类 | ❌ JDK 11 用 ClassLoaderValue<Constructor<?>> proxyCache 按 loader+接口集合缓存（② 段实测）；JDK 8 用 WeakHashMap 系 |
| getProxyClass 是推荐的入口 | ❌ JDK 9 起 deprecated；newProxyInstance 不废弃 |
| SPI 靠扫描 classpath 下所有类 | ❌ 三要素：接口 + 实现 + META-INF/services/<接口 binary name>；JDK 9 模块路径另读 provides/uses |
| 配置文件名用接口简单名 | ❌ 用 binary name，嵌套接口带 $（⑦ 段 ProxySpiDemo$SpiService） |
| ServiceLoader.load 会立即加载所有实现 | ❌ 懒加载；iterator()/stream()/findFirst() 才 Class.forName + 实例化，且缓存在 instantiatedProviders |
| iterator() 与 stream() 串在同一条查找链上 | ❌ 两条独立链：iterator 用 instantiatedProviders+lookupIterator1 取 S，stream 用 loadedProviders+lookupIterator2 取 Provider；reload() 一并清空 |
| 每次迭代都 new 一个实现类 | ❌ 两次 iterator().next() 是同一实例（⑧ 段实测）；reload() 清缓存后才是新实例 |
| ServiceConfigurationError 是 Exception | ❌ 是 Error；catch (Exception) 接不住，示例 call 用 catch (Throwable)（⑩ 段） |
| stream()/findFirst() 属于 JEP 261 | ❌ 是 JDK 9 同版本的 API 补齐，不属于 JEP 261 内容本身；与 ofNullable 不属于 JEP 280 同类 |
| stream()/findFirst() 是 JDK 8 就有的 | ❌ JDK 9 新增；Provider.type() 不实例化，Provider.get() 才实例化 |
| JDK 11 有公开的 load(Module, Class) 重载 | ❌ javap java.util.ServiceLoader 只列 load(Class)/load(Class,ClassLoader)/load(ModuleLayer,Class)/loadInstalled(Class) 四个公开重载 |
| ServiceLoader.load(S.class) 用当前类的加载器 | ❌ 默认用 TCCL；⑨ 段 app loader 直接 load 发现 0，设置 TCCL 后才发现 [Alpha, Beta] |
| 双亲委派与 SPI 方向一致 | ❌ 双亲委派自下而上委托，SPI 借 TCCL 自上而下发现子加载器的实现，是经典"破坏委派" |
| JDBC 4.0 之前必须 Class.forName 加载驱动 | ❌ JDBC 4.0 起 DriverManager 用 ServiceLoader 自动发现；Class.forName 是旧写法 |
| JDK 9 后 SPI 只读 module-info | ❌ layer==null 时先 ModuleServicesLookupIterator（ServicesCatalog/provides）再 LazyClassPathLookupIterator（META-INF/services）；layer!=null 才只走 LayerLookupIterator |
| provides 的实现类必须 exports 包 | ❌ 不必导出给消费者，服务类型可访问即可；uses 缺失时 checkCaller 抛 ServiceConfigurationError |
| CGLIB 是 JDK 代理的封装 | ❌ 生成目标类子类做字节码增强，能代理类不能代理 final；Spring AOP 两条路都备着 |
| MethodHandle/invokedynamic 属于代理机制 | ❌ 属 java.lang.invoke 签名多态调用，服务 Lambda 与 JEP 280 字符串拼接，与代理不是一套 |
| JIT/逃逸分析参与代理类生成 | ❌ 全表标注 "#35 JIT 无关"；代理生成是 ProxyGenerator 的运行期字节码定义 |
| Spring Boot 自动配置就是 JDK SPI | ❌ spring.factories / AutoConfiguration.imports 与 Dubbo SPI 都是框架自定义扩展点，不是 java.util.ServiceLoader |
| --add-opens 能解决 SPI 找不到实现 | ❌ 它解决的是 JDK 16（JEP 396）后反射强封装；SPI 排障看配置路径、loader/TCCL、uses/provides |
| Proxy 与 ServiceLoader 都是 JDK 9 才有的 | ❌ Proxy @since 1.3、ServiceLoader @since 1.6；JDK 9 JEP 261 只是加模块路径分支、stream()/findFirst() 与动态模块 |

---

> 考察逻辑：这是"运行期扩展点"的题，**第一原理**是动态代理把"调用"延后到运行期分派、ServiceLoader 把"实现"延后到运行期发现；越过编译期绑定，就都要面对类加载器、访问控制与缓存。
> $Proxy 结构 → InvocationHandler 三参数 → SPI 三要素 → newProxyInstance/proxyCache → 生成类方法体与异常包装 → ServiceLoader 内部迭代器与 reload → TCCL 破坏委派 → 模块路径分支 → 动态模块 → 四类机制划界 → 两组缓存坐标 → 框架落点 → 配置治理 → 线上排查 → 综合代码六问 → 选型矩阵 → 版本线 → JPMS 对齐 → 体系联动 → 团队规约 → 四类判据。
> 最能照妖的是"继承 Proxy+final 所以只能代理接口"、"proxyCache 按 loader+接口集合、instantiatedProviders 按实例"、"ServiceConfigurationError 是 Error"、"TCCL 方向反转"、"com.sun.proxy.$Proxy0 只是 JDK 11 未命名模块的取值"——讲通就是 P6+；再能讲清"一个延后调用、一个延后发现，两者都靠缓存与访问控制收敛代价"、"模块目录与类路径配置是两类来源、layer 决定走哪条查找链，强封装与 SPI 发现互不解决"的体系划界，就是 P7+ 架构视角。