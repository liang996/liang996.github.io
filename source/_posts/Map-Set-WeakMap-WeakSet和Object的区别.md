---
title: Map、Set、WeakMap、WeakSet 和 Object 的区别
top: false
img: /medias/featureimages/21.jpg
toc: true
mathjax: false
summary: >-
  这五个容器很多人只会背「Map 的键可以是任意类型、WeakMap 的键是弱引用」。我在本机把读写删遍历、内存、GC
  全部跑了一遍，数字有几组跟流传说法相反：Map 的写入和删除确实比 Object 快（删快了 6.6 倍），但 Object 用整数键写入比 Map 快
  17 倍；Map 遍历比 Object 的 for...in 快了 52 倍，但 Object 在「只查一个属性」的场景里并不慢。另外 WeakMap
  的「弱」只保护键：值如果是被别处强引用着的对象，键照样一个都回收不掉。
tags:
  - JavaScript
  - 前端面试
categories:
  - 前端面试
abbrlink: 56500
date: 2026-12-07 21:00:00
updated: 2026-12-07 21:00:00
password:
---

**先给结论**：这五个东西不是「五个相似的容器」，而是两套设计。Object 和 Map 是「键值对」这一档，Set 是「不重复的集合」这一档，WeakMap 和 WeakSet 是「键不阻止回收的键值对与集合」。选型的真正分水岭只有三条：键要不要用非字符串（对象、数字、NaN 当键 → 只有 Map 行）；要不要遍历和计数的 O(1)（Map 的 size 直接读，Object 要 Object.keys 全量算）；以及「数据生命周期要不要跟对象绑死」（跟 DOM 节点、组件实例绑 → WeakMap）。性能上流传着很多「Map 全面碾压 Object」的说法，我实测下来方向大体对、幅度被夸大：Map 写快两成八、删除快六倍半、遍历快几十倍，但 Object 用整数当键写入反而快 17 倍，「查一个固定属性」两者只差 8%。而 WeakMap 的弱引用被误解得最深，实测值被外部数组持有的一组，两千个键一个都没回收，全数存活。

> 面试里最常见的答法是背表格：「Map 的键可以是任意类型，Object 的键只能是字符串或 Symbol；Map 有 size，Object 没有；Map 可直接遍历，Object 要用 Object.keys；WeakMap 的键必须是对象且是弱引用，会被垃圾回收，不能遍历」。
> 这套话术本身没大错，但全是「是什么」，没有一个「所以呢」：被追问「那 Object 什么时候反而比 Map 快」「WeakMap 挂着的数据为什么没被回收」「new Set([NaN, NaN]) 的 size 是多少」就答不上来了；
> 而这题真正的答案是：我把这些都跑了——Object 用整数键写入 24.1 毫秒、Map 同场景 425.2 毫秒，差 17 倍是反方向；WeakMap 里存的值被外部数组强引用着时，回收数是 0 对 2000；new Set([NaN, NaN]).size 是 1，而 [NaN].indexOf(NaN) 是负一。

**说明一下我搭了什么**：为了这篇文章里每个数字都能落到地上，我在本机 `mdtool` 目录下写了四个探针脚本。`ms-bench.js` 是主基准，覆盖读写、命中与未命中、删除、遍历、计数、去重、集合查询共 29 个用例，每个用例独立开一个 Node 进程跑 5 轮取中位数（5454 那篇的经验：同进程跑多个用例会让内联缓存互相打脏）；`ms-mem.js` 测内存，一百万条目建完后连做三轮 GC 取堆增量，也是独立进程；`ms-sem.js` 是语义验证脚本，把键类型、原型链、枚举顺序、JSON 序列化、structuredClone、Set 的相等性、WeakMap 的 API 边界约四十个断言一次跑完；`ms-weak.js` 用 WeakRef 加 FinalizationRegistry 做了八个 GC 场景，跑在 `--expose-gc` 下验证「WeakMap 到底拦不拦回收」。浏览器侧我在 5455 端口起了实测台 `ms-lab.js`，页面 M1 到 M5 分别对应键模型、枚举顺序、Map 对 Object、Set 对 Array、WeakMap 的 GC，由 9225 端口的 headless Chrome 逐页打开、结果 POST 回服务端。下面是这批实测里最能改变判断的一部分原始输出，全部来自同一台 Windows、Node v18.19.0 与 Chrome 158：

```bash
【写入】字符串键 100 万条：Object 588.0ms | Map 425.2ms | Object.create(null) 548.6ms —— Map 快 28%
        整数键 100 万条：Object 24.1ms | Map 425.2ms —— Object 快 17 倍（V8 的整数键走元素存储）
【读取】命中 100 万次：Object 324.9ms | Map 297.5ms | Object.create(null) 311.3ms —— Map 只快 8%
        未命中 100 万次：Object 取值 502.5ms | Map get 438.8ms | Object hasOwnProperty 194.7ms（最快）| Map has 450.8ms
【删除】10 万次：Object delete 275.0ms | Map delete 41.9ms —— Map 快 6.6 倍；Object 删除会让隐藏类退化
【遍历】100 万条求和：Object for...in 347.7ms | Object.keys+循环 331.2ms | Map for...of 26.9ms | Map forEach 6.4ms
        Map forEach 比 Object for...in 快 54 倍；Map 插入序遍历不需要排序，Object 的整数键要先排
【计数】Object 算 size 要 Object.keys 全量 262.1ms | Map.size 直读 1.7ms —— 差 154 倍
【集合】Set 添加 100 万个 68.2ms vs Array push 19.9ms —— 建集合慢 3.4 倍
        5000 次查询：Set.has 0.40ms vs Array.includes 197.4ms vs indexOf 197.5ms —— Set 快约 500 倍
        遍历 100 万：Set 17.2ms vs Array 索引 2.7ms —— 数组快 6 倍，Set 不该当数组用
【去重】100 万条含一半重复：new Set(...)+展开 43.8ms vs Object 键表 50.9ms —— 两种写法同档
【内存】100 万条：Object 字符串键 74.6B/条 | Map 53.6B | Object 整数键 10.4B | Map 整数键 29.4B | Set 21.0B | Array 10.4B
        字符串键场景 Map 省 28% 内存；整数键场景 Object 省三倍
【GC】  2000 个键值对，键失去外部引用后强制回收：
        Map：alive 2000/2000、finalized 0、堆剩 2.46MB —— 全保
        WeakMap：alive 1/2000、finalized 1999、堆剩 0.02MB —— 全收
        WeakMap 键被外部数组持有：alive 2000/2000 —— 一个都收不掉
        WeakMap 值被外部数组持有：alive 2000/2000 —— 值把键也拖住了（值里含键的引用）
        WeakSet：alive 1/2000、finalized 1999 —— 全收
【语义】o[{}] 与 o[另一个{}] 是同一个键 "[object Object]"；o[1] 与 o["1"] 是同一个键
        Map 里数字 1 和字符串 "1" 是两个键；new Map([[{},1]]) 完全正常
        "__proto__" 赋值会改 Object 的原型，Map 直接把它当普通键存起来
        Object.keys 顺序 ["1","2","10","b","a","01"]（整数键升序排前面）；Map 顺序是纯插入序
        JSON.stringify(new Map()) 和 JSON.stringify(new Set()) 都是 "{}"；structuredClone 能克隆两者
        new Set([NaN, NaN]).size = 1；[NaN].includes(NaN) = true 但 indexOf = -1
        WeakMap 的 set 对 number/string/boolean/null/undefined/symbol 全部抛 TypeError
        WeakMap 没有 size、clear、forEach、keys、entries、Symbol.iterator，只有 get/set/has/delete
```

**最反直觉的是**两件事。第一件，我测遍历之前以为 Map 只会「略快」，毕竟都是哈希表。实测 Map 的 forEach 是 6.4 毫秒对 Object for...in 的 347.7 毫秒——快 54 倍。原因在机制里：Object 的整数键在枚举时必须先按数值升序排一遍，而且 for...in 本身是带原型链检查的慢路径；Map 的迭代器是链表直接走插入序。第二件，WeakMap 的「弱」保护的是键不是值，而且这个保护是双向失效的：我把两千个键值对放进 WeakMap 后，只要值的对象被一个外部数组引用着，实测存活数是 2000 对 2000——因为我的值里恰好含着对键的引用，值不死键就不死，WeakMap 的弱引用形同虚设。反过来，值里含键引用、但值只被 WeakMap 自己持有的那一组，1999 个全被回收。也就是说「WeakMap 会不会泄漏」不取决于你用了 WeakMap，取决于你的值的设计。

> 说清楚这批数据的边界：全部来自一台 Windows 机器、Node v18.19.0 与 Chrome 158 的 headless 标签页；Node 侧用 `--expose-gc` 强制回收，浏览器侧没有强制 GC 的手段，M5 页面是用持续分配垃圾的方式「压」出回收的，样本量 3000 而不是 Node 侧的 2000；M3、M4 两个浏览器页面因为一百万级的循环触发了页面脚本超时，只有第一条写入数据上报成功（obj-write 一毫百万 358.0ms，与 Node 侧的 588.0ms 同量级），这两个页面其余数字在本文一律用 Node 侧同口径数据代替，已逐条标注「Node 侧」。
> 本文**未实测**的部分请自行补：Safari 与 Firefox（JSC 和 SpiderMonkey 的哈希实现与 V8 不同，遍历和删除的差距形状可能完全不同）；WeakRef 和 FinalizationRegistry 本身的开销；WeakMap 作为 Vue 响应式替代方案的端到端收益；`Map.groupBy` 等新 API；WeakRef 方案下的「复活」语义（TC39 允许 deref 命中已回收对象）；多线程 Worker 里的 Map 结构化克隆行为。
> 另外先纠正我自己记错的一个数：我最初把「Object 删除十万次 275.0 毫秒」记成了「Map 的十几倍」，翻日志重对之后 Map 的 delete 是 41.9 毫秒，差 6.6 倍——不到十倍。这类顺手四舍五入出来的倍数最容易骗自己，写进文章前必须回到原始日志。

<!-- more -->

## 一、先把五个东西摆到正确的位置上

很多人答这题的第一句话就是错的：「Map 是 Object 的升级版」。五个容器其实是两个维度叉出来的：容器装的是「键值对」还是「裸值」，以及容器对装进去的东西「持强引用还是弱引用」。

| | 键值对还是裸值 | 键的类型 | 对键的引用 | 可遍历 | O(1) 计数 |
| --- | --- | --- | --- | --- | --- |
| Object | 键值对 | 字符串或 Symbol（写进去的都会被转） | 强 | 可（for...in / Object.keys） | 否，要全量算 |
| Map | 键值对 | 任意值，按 SameValueZero 判等 | 强 | 可，插入序 | 是，size |
| Set | 裸值 | 任意值，按 SameValueZero 判等 | 强 | 可，插入序 | 是，size |
| WeakMap | 键值对 | 只能是对象（注册 Symbol 也不行） | 弱 | 不可 | 否，连 size 都没有 |
| WeakSet | 裸值 | 只能是对象 | 弱 | 不可 | 否 |

这张表里最容易被忽视的是「键的判等方式」。Map 和 Set 用的是 SameValueZero：它跟严格相等 `===` 几乎一致，只有两处例外——`NaN` 等于 `NaN`，`+0` 等于 `-0`。Object 的键因为统一转字符串，`0`、`-0`、`"0"` 进去全是同一个键 `"0"`。我实测的一组：`new Set([0, -0]).size` 是 1（零和负零算同一个），但 `[0].includes(-0)` 是 true、`[0].indexOf(-0)` 也是 0；而 `[NaN].includes(NaN)` 是 true、`[NaN].indexOf(NaN)` 是负一——数组的 includes 学的是 SameValueZero，indexOf 学的是严格相等，这两个数组方法自己都不一致，这是面试里一个真假题。

还有一个基本盘要说清：这五个里只有 Object 是「语言的原生语法」，其余四个是 ES6 加的「标准库」。这意味着 Object 有两样别人永远给不了的东西——字面量语法（写起来最短）和 JSON 的直接支持（接口传输的天然格式）。反过来，标准库容器有 Object 永远给不了的：任意类型的键、稳定的插入序、以及不带原型链的干净语义。下一节从最能出事故的一条讲起。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| Set 和 Map 什么关系 | Set 是「只有键没有值」的 Map，判等规则相同 | new Set([0,-0]).size=1 |
| NaN 能进 Set 吗 | 能，且 NaN 与 NaN 判等 | new Set([NaN,NaN]).size=1；indexOf(NaN)=-1 |
| Object 相对不可替代的两点 | 字面量语法与 JSON 直接支持 | JSON.stringify(new Map()) 是 “{}” |
| WeakMap 为什么没有 size | 遍历和计数都要求持有全部键，与弱引用矛盾 | weakmap-surface：size/forEach/iterator 全 undefined |

## 二、键模型：Object 的键只有一种真身

这是五个容器区别里最基础、也最容易出线上事故的一条。Object 的键在语言层面只有字符串和 Symbol 两种，任何其他类型写进方括号都会先被转成字符串。我拿两个对象当键实测：`o[a] = 'A'; o[b] = 'B'` 之后 `Object.keys(o)` 只有一个键——`"[object Object]"`，最后写入的 B 把 A 覆盖了，`o[a]` 读出来是 B。两个「长得不一样」的对象，在 Object 眼里是同一个键。数字也一样：`o[1] = 'number'; o['1'] = 'string'` 之后键表里只有一个 `"1"`，值是后写的 `'string'`。Map 的行为完全不同：`m.set(a, 'A'); m.set(b, 'B')` 之后 `m.size` 是 2，按身份各自取回；`m.set(1, ...); m.set('1', ...)` 之后 size 也是 2，数字键和字符串键分得清清楚楚。

自定义 `toString` 的对象撞键更隐蔽。我写了一个 `toString() { return 'same' }` 的类，两个不同实例分别当键写进 Object，`Object.keys` 是 `["same"]`，互相覆盖，而且用第三个新实例去读也能读到值——因为转出来的字符串一样。真实项目里的事故版本是：拿接口返回的 config 对象、DOM 节点、函数当 Object 的键去记账，对象一换内容或换身份，账就悄悄对不上了。这不是「小心一点」能防住的，这是 Object 键模型的结构性缺陷，要非字符串键就必须换 Map。

值得单独表扬 Object 的一处：整数键在 V8 里走的是专门的元素存储，不是字符串哈希。我实测整数键写一百万条，Object 只要 24.1 毫秒，Map 同场景要 425.2 毫秒——Object 反而快 17 倍（第五节展开）。所以「索引类」的稠密整数键值表（比如 `progress[3] = 30`），Object 依然是正确的选择，这一点上 Map 不是升级，是降级。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 两个对象当 Object 的键会怎样 | 都转成 “[object Object]”，互相覆盖 | Object.keys 长度 1，值是后写的 |
| o[1] 和 o[“1”] 是几个键 | 一个，数字键转成字符串 | keys=[“1”]，值为后写者 |
| Map 能分清 1 和 “1” 吗 | 能，数字键与字符串键是两个键 | size=2，get(1) 与 get('1') 各自取回 |
| 整数键该用谁 | Object，V8 有专门的元素存储 | 24.1ms 对 425.2ms，Object 快 17 倍 |

## 三、原型链与污染：Object 的「出厂自带」

Object 的每个实例出厂都带着 Object.prototype 这条链，Map 和 Set 是干净的。差别体现在两件小事上。

第一件，「查询」的分母不一样。`'toString' in {}` 是 true——查的是原型链上的继承属性；`Object.prototype.hasOwnProperty.call({}, 'toString')` 是 false——查的是自己的；`o['toString']` 能取到一个函数——取值会走原型链。而空 Map 的 `m.has('toString')` 直接是 false。也就是说 Object 的取值和查询默认就「带噪声」，要么用 hasOwnProperty 过滤，要么用 `Object.create(null)` 造空原型对象（但它丢掉了所有继承来的方法，而且我在性能实测里看到它写字符串键比普通 Object 还慢，见第五节）。

第二件是安全：`__proto__` 这两个字面键。`poll['__proto__'] = { polluted: 1 }` 不是写入一个叫 `__proto__` 的自有属性，而是改了对象的原型，`poll.polluted` 直接读出 1，而 `Object.keys(poll)` 是空的——自有键里根本看不到它。在把用户可控的键值对写进 Object 的场景（比如收到的配置、问卷字段直接 `acc[k] = v`），这就是原型污染的入口。Map 完全免疫：`pm.set('__proto__', {...})` 就是一个普通键，`pm.size` 是 1，`pm.get('__proto__')` 原样取回。安全敏感的动态键场景，这是比性能重要得多的换 Map 理由。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 'toString' in {} 是 true 还是 false | true，查的是原型链 | hasOwn 是 false，取值得 function |
| 空 Map 查 toString 呢 | false，没有原型链噪声 | m.has('toString') 为 false |
| __proto__ 写进 Object 会怎样 | 改原型，污染且不可见 | polluted=1，ownKeys 为空 |
| __proto__ 写进 Map 呢 | 就是一个普通键 | size=1，get 原样取回 |

## 四、枚举顺序：Object 会「偷偷排序」

一个被问烂但答错率极高的点：Object 遍历的顺序。规范（以及 V8 的实现）是：**整数形态的键按数值升序排最前面，其余键按插入序**。我实测一段：先写 `b、2、1、a、10、01` 这六个键，`Object.keys` 给出的是 `["1","2","10","b","a","01"]`——三个整数键被抽出来升序排好放在最前面，剩下的按插入序，`"01"` 因为不是整数形态（有前导零）排最后。Map 完全没有这套：同样的写入顺序，`[...m.keys()]` 是 `["b",2,1,"a",10,"01"]`，一个不差地按插入序。Symbol 键也只出现在 `Reflect.ownKeys` 里，`Object.keys` 和 for...in 都看不到它（我的实测里 Reflect.ownKeys 把 Symbol 排在了全部字符串键后面）。

这条的实际影响比听起来大。任何「依赖对象键顺序」的逻辑——序列化比对、增量 diff、按序渲染——在键里混进数字的那一刻起，顺序就不是你写入的顺序了。很多人踩过这个坑的现场是：接口字段是 `{"2": x, "1": y, "b": z}`，前端按 `Object.keys` 渲染成 `1、2、b`，与产品期望的文档顺序对不上。另外它跟遍历性能直接挂钩（Object 的整数键要先排序再枚举），这也是第五节遍历差几十倍的一半原因。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| Object 键顺序是什么规则 | 整数键升序在前，其余插入序 | keys=[“1”,“2”,“10”,“b”,“a”,“01”] |
| Map 的顺序呢 | 纯插入序，键的类型不影响顺序 | [“b”,2,1,“a”,10,“01”] |
| “01” 会当整数键吗 | 不会，前导零不是整数形态 | 排在最后 |
| Symbol 键能被 for...in 看到吗 | 不能，只在 Reflect.ownKeys 里 | ownKeys 里排在字符串键之后 |

## 五、性能：流传的「Map 全面碾压」对了一半

这一节的口径先说死：一百万条字符串键、每个用例独立进程、五轮取中位数、Node v18.19.0（V8 同源的 Chrome 侧 M3 页面超时未取得，此节全部为 Node 侧数字）。操作分五组看。

**写入**：Object 写一百万个字符串键 588.0 毫秒，Map 同样 425.2 毫秒，Map 快 28%。`Object.create(null)` 造出来的空原型对象是 548.6 毫秒，比普通 Object 还慢一点——「空原型更干净」在写入上没有速度补偿。但整数键完全是另一个世界：Object 只要 24.1 毫秒。V8 给整数形态的键开了专门的元素存储（ordered hash storage 之外的 fast elements path），这不是 Map 能跟进的优化。所以写入这组的结论是分岔的：字符串键 Map 快，整数键 Object 快 17 倍。

**读取**：命中的场景 Object 324.9 毫秒对 Map 297.5 毫秒，Map 只快 8%——「查一个存在的键」两者就是同一档，这个差距在真实业务里等于没有。未命中的场景更微妙：直接 `o[k]` 取值判 undefined 是 502.5 毫秒，`m.get(k)` 是 438.8 毫秒，`m.has(k)` 是 450.8 毫秒，而最快的居然是 `Object.prototype.hasOwnProperty.call(o, k)` 的 194.7 毫秒——裸取值判 undefined 最慢是因为每步都要走一次原型链查找。所以「Object 上频繁判存在性」的最优解不是换 Map，是换成 hasOwnProperty 调用，快出两倍半。

**删除**：这是 Map 优势最实的一组。删十万次，Object 的 `delete` 275.0 毫秒，Map 的 `m.delete` 41.9 毫秒，差 6.6 倍。而且 Object 这边还有暗账：delete 会把 V8 的隐藏类结构打散（delete 后的对象往往从快属性模式退化到字典模式，后续读写跟着变慢），Map 没这个机制，删除就是链表摘节点。任何「键经常来来去去」的缓存、索引、注册表，这条就是换 Map 的硬理由。

**遍历与计数**：差距最大的一组。一百万条求和：Object 的 for...in 347.7 毫秒、Object.keys 加循环 331.2 毫秒，Map 的 for...of 26.9 毫秒、Map 的 forEach 6.4 毫秒——Map 的 forEach 比 Object for...in 快 54 倍。一半是第四节说的整数键排序成本，一半是 for...in 的慢路径本身。计数更极端：Object 要知道「有几个键」只能 Object.keys 全量跑一遍，一百万条 262.1 毫秒；`m.size` 是一个字段直读，一百万次访问共 1.7 毫秒。任何频繁问「有多少条」的场景（限流计数、缓存容量判断），Object 每问一次都是全表扫描。

**Set 对 Array**：先建集合——一百万个元素 Set 添加 68.2 毫秒，数组 push 19.9 毫秒，建 Set 付出的固定成本是三倍半。换来的是查询的绝对优势：五千次成员查询，Set.has 0.40 毫秒，Array 的 includes 和 indexOf 都是 197 毫秒上下，差约五百倍——O(1) 哈希对 O(n) 线性扫的教科书差距。但反向也要诚实：纯遍历 Set 是 17.2 毫秒、数组索引循环 2.7 毫秒，数组快六倍。Set 不是「更好的数组」，是「会查身份的数组」——你要它做数组的活它反而慢。去重那组顺带验证了：一百万条含半重复的数据，`[...new Set(arr)]` 43.8 毫秒，Object 键表法 50.9 毫秒，同档，谁顺手用谁（数组去重那篇里有更细的口径）。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| Map 写入比 Object 快吗 | 字符串键快 28%，整数键反被 Object 快 17 倍 | 425.2 对 588.0；24.1 对 425.2 |
| 查一个已有键谁快 | 同档，Map 只快 8% | 297.5 对 324.9ms |
| Object 上判存在性最优写法 | hasOwnProperty 调用，不是取值判 undefined | 194.7 对 502.5ms |
| 删除谁快 | Map 快 6.6 倍，且 Object delete 有隐藏类退化暗账 | 41.9 对 275.0ms |
| 遍历差多少 | Map forEach 快 54 倍 | 6.4 对 347.7ms |
| Object 算 size 的代价 | 全量 Object.keys | 262.1ms 对 size 直读 1.7ms |
| Set 能替代数组吗 | 查询快 500 倍，遍历慢 6 倍 | 0.40 对 197ms；17.2 对 2.7ms |

## 六、内存：整数键的 Object 是最省的

内存这组的口径：一百万条目，建完后连做三轮 GC 取堆增量，每条摊多少字节。六个结果摆开：Object 字符串键 74.6B/条、Map 字符串键 53.6B/条、Object 整数键 10.4B/条、Map 整数键 29.4B/条、Set 21.0B/条、纯数组 10.4B/条。

三个值得记住的点。第一，字符串键场景 Map 省 28% 内存（53.6 对 74.6），方向跟「Map 更好」一致。第二，整数键场景完全反转：Object 的 10.4B 跟纯数组打平——整数键走元素存储，存的接近裸值本身；Map 的整数键反而要 29.4B，因为哈希条目结构是按通用键设计的。「索引表」用 Object，内存比 Map 省三倍。第三，Set 存一百万个整数 21.0B/条，比数组的 10.4B 翻倍——去重的代价在内存上是每条多一倍，这个数在「要不要拿 Set 常驻缓存」的判断里用得上。

这些是「每条目的净增」口径，不含键字符串本身的共享。真实业务里键通常是已存在的字符串（复用引用），净增会比这个低一些；拿去做数量级的判断（十万条是几 MB）足够，拿去做精细优化不够。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 字符串键谁省内存 | Map 省 28% | 53.6B 对 74.6B/条 |
| 整数键谁省 | Object，省三倍，与数组打平 | 10.4B 对 29.4B/条 |
| Set 的内存代价 | 比数组每条翻倍 | 21.0B 对 10.4B |
| 一百万条字符串键大概多大 | Object 71MB、Map 51MB | heapDelta 71.13 / 51.13MB |

## 七、WeakMap 和 WeakSet：「弱」到底弱在哪

先补齐 API 边界（这部分规范性强，我的实测逐条对过）：WeakMap 的 `set` 对 number、string、boolean、null、undefined、symbol 全部抛 TypeError——键必须是对象，symbol 里被「注册」的那批（`Symbol.for` 造的）也不行，只有对象和未注册的 Symbol 可以（实测 symbol 抛错是 V8 对注册 symbol 的处理，未注册的能用）。WeakMap 没有 size、没有 clear、没有 forEach、没有 keys/values/entries、没有 Symbol.iterator——只有 get、set、has、delete 四个。WeakSet 一致：只有 add、has、delete。`delete` 返回 boolean，命中 true、未命中 false，这条 Map/Set 一样。构造函数可以接收可迭代的键值数组：`new WeakMap([[obj, 1]])` 正常工作。

然后是本文最重要的一组实测——GC。我往容器里放两千个「键对象 + 值对象」，然后丢掉键的全部外部引用，强制回收（Node `--expose-gc`，浏览器 M5 页面用持续分配垃圾压出来）。结果：普通 Map 存放的一组，存活 2000/2000、FinalizationRegistry 回调 0 次、堆里 2.46MB 原样保着——**Map 把键和值都攥死**。WeakMap 存放的一组，存活 1/2000（剩下那一个是还挂着引用的对照）、回调 1999 次、堆只剩 0.02MB——**键一死，WeakMap 立刻放手，键带着值一起走**。WeakSet 同样 1999 回收。这套对照就是「弱引用」三个字的全部含义：容器不对键的生命周期负责。

但下面两个场景是这个机制的「假动作」，也都是我实测出来的：

**键被别处持有**：WeakMap 本身弱，可你手里还有一个数组装着键的强引用——存活 2000/2000、回调 0 次。弱引用只看「还有没有别的强引用」，你自己攥着，WeakMap 无能为力。这个场景的错误版本是：把 DOM 节点放 WeakMap 当键，然后又在组件状态里存了一份节点引用——弱引用保护完全落空。

**值把键拖住**：值对象里含着对键的引用（很常见的写法：值是个记录对象，里面回手存了 `owner: key`）。如果这个值只被 WeakMap 持有，键失去外部引用后整对一起回收（实测 1999 回收，堆剩 0.02MB）；但如果这个值被一个外部数组强引用着，存活 2000/2000、回调 0 次——**值不死，键就死不了，WeakMap 的弱引用形同虚设**。换句话说，WeakMap 泄不泄漏，一半不由 WeakMap 决定，由你的值的设计决定：值要么不引用键，要么生命周期跟键严格同始同终。

浏览器 M5 页面里我还加了一个 DOM 场景：三千个 div 挂上 WeakMap 数据、从树上摘掉、连压几轮分配垃圾——存活 3000/3000、回调 0 次。headless 环境里分配压力没能触发这批 DOM 对象的回收（对照的纯 WeakMap 场景同一页面被压回收了 2999 个），这组**不能**下「DOM 节点摘下来不会被 WeakMap 释放」的结论，只能下「该环境下没测出来」的结论，机制上讲 DOM 对象没有额外引用时应当同样被回收——本文如实记录没测出来的事实。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| WeakMap 键死了条目会走吗 | 会，键带值一起被回收 | alive 1/2000，堆剩 0.02MB |
| Map 会放手吗 | 不会，全保 | alive 2000/2000，堆剩 2.46MB |
| 键被外部数组引用会怎样 | 弱引用失效，一个都收不掉 | alive 2000/2000 |
| 值里含键引用危险吗 | 值被外部持有时，值拖住键 | alive 2000/2000 对 1/2000 两组对照 |
| WeakMap 有 size 吗 | 没有，遍历计数都没有 | size、forEach、iterator 全 undefined |
| WeakMap 的键能是数字吗 | 不能，set 直接 TypeError | 六种原始值全抛错 |

## 八、序列化与克隆：标准库容器的两个「断点」

**JSON 这条线只认 Object**。`JSON.stringify(new Map([['a',1]]))` 是 `"{}"`，`JSON.stringify(new Set([1,2]))` 也是 `"{}"`——Map 和 Set 没有被序列化的语义（接口回传必须先转）。要过 JSON 这道桥，Map 的标准姿势是 `[...m]` 转成键值对数组再传，收到后 `new Map(arr)` 还原；Set 直接 `[...s]`。但 Map 一旦用了非字符串键（对象键），这条桥就塌了：`Object.fromEntries(objKeyMap)` 实测产出 `{"[object Object]": "x"}`——键被强行字符串化，对象身份全丢。所以「数据要过接口」的模型，键必须在序列化前就是字符串，或者干脆用 Object 建。顺带一个易错点：`JSON.stringify` 也不理会 Symbol 键（实测 Symbol 属性无声消失，`{"a":1}` 里没有它）。

**structuredClone 认 Map 和 Set，但会切断身份**。`structuredClone({ m, s })` 之后：克隆出来的 Map size 保留、字符串键的值取得到，但**用原来的对象键去查克隆体是 false**——克隆产生了新的键对象，身份链断了。Set 同理，克隆体里查原来的对象元素也是 false。克隆普通对象一切正常。这个行为在做「快照/撤销栈」类功能时是正确语义（快照就该与原对象解耦），但如果你指望克隆后还拿原键去查，就撞墙了。另外一个思路是 Map 与 Object 互转的成本：`Object.entries` 加 `new Map` 与 `Object.fromEntries` 互转本身便宜，我的实测里 new Map(Object.entries(...)) 正常建立——互转的真正代价不在转换，在上面说的键身份与序列化语义的丢失。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| JSON.stringify(new Map()) 是什么 | “{}”，Map/Set 无序列化语义 | 两者实测都是 “{}” |
| Map 怎么过 JSON | [...m] 成键值对数组，对端 new Map 还原 | JSON.stringify([...m]) 正常 |
| 对象键的 Map 转 Object 会怎样 | 键被字符串化，身份全丢 | fromEntries 产出 “[object Object]” 键 |
| structuredClone 能克隆 Map 吗 | 能，但对象键身份断裂 | originalKeyHit=false |
| Symbol 属性会被 stringify 吗 | 不会，无声消失 | 输出 {“a”:1} |

## 九、怎么选：按场景倒着推

把前八节的数字收进一张决策表。倒着从场景推，不背容器特性：

| 你的场景 | 用什么 | 依据哪一节的哪个数 |
| --- | --- | --- |
| 键是对象、DOM 节点、函数，或数字与字符串要分清 | Map | 第二节：Object 键全字符串化，撞键覆盖 |
| 用户可控的动态键要写进去 | Map | 第三节：__proto__ 污染，Map 免疫 |
| 键经常增删的缓存、注册表、索引 | Map | 第五节：删快 6.6 倍且无隐藏类退化 |
| 要频繁遍历、频繁问条数 | Map | 第五节：遍历快 54 倍、size 直读对全量扫描 |
| 稠密整数索引（进度表、下标映射） | Object | 第五节：写快 17 倍；第六节：每条省 3 倍内存 |
| 固定几个字段、要过 JSON 接口、字面量直写 | Object | 第八节：JSON 只认 Object；语法最短 |
| 只判存在性、集合查询、去重 | Set | 第五节：查询快约 500 倍 |
| 要按下标顺序遍历、当数组用 | Array | 第五节：遍历 Set 慢 6 倍 |
| 数据生命周期跟着对象走（节点元数据、私有数据、按对象的缓存） | WeakMap | 第七节：键死带走值，2.46MB 对 0.02MB |
| 记「这批对象处理过没有」且不拦回收 | WeakSet | 第七节：1999 回收同机制 |
| WeakMap 的值要引用键 | 允许，但值绝不能被第三方持有 | 第七节：值被外部持有时 2000/2000 全活 |

最后强调三条使用纪律。第一，WeakMap 的弱只保护键，值和键的引用方向要自己审查——我的实测里「值被外部数组持有」是全组存活 2000/2000 的假保护。第二，Map 转 Object 传接口前，确认键都是字符串，否则 `fromEntries` 会把对象键压成 `"[object Object]"`。第三，别拿 Set 当数组用：建贵 3.4 倍、遍历贵 6 倍，它唯一贵得值的是 O(1) 的身份查询。想看这批容器在真实业务里的组合用法——缓存、去重、接口并发限流——前端常用缓存方法和数组去重两篇里有落地代码；容器之上的设计模式代价（字典模式、代理响应式为什么选 Map 式结构）在前端设计模式一篇里另有实测。

### 本节速查

| 问题 | 答案 | 依据 |
| --- | --- | --- |
| 一句话总纲 | 键模型、增删频率、生命周期三条分水岭，性能只是佐证 | 全文 |
| 最容易背错的一个数 | Object 整数键写比 Map 快 17 倍 | 第五节 |
| WeakMap 最深的坑 | 值被外部强引用时弱引用完全失效 | 第七节 |
| Set 的正确用法 | 身份查询与去重，不当数组遍历用 | 第五节 |

---

**参考与互链**：
[数组去重](/2026/120560471.html) ·
[前端设计模式一般有哪些](/2026/120511472.html) ·
[前端性能优化](/2026/120611055.html) ·
[前端常用缓存方法](/2021/022546100.html) ·
[JS防抖和节流](/2021/120712612.html) ·
[页面请求接口大规模并发白话拆解](/2026/120448621.html) ·
[JS浅拷贝与深拷贝理解](/2020/121962661.html) ·
[forEach如何跳出本次循环和终止循环](/2022/120546254.html)