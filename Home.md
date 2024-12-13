Welcome to the Personal_OpenClash_Rules wiki!
> 原文地址 [https://sspai.com/prime/story/automating-rime-with-librime-lua](https://sspai.com/prime/story/automating-rime-with-librime-lua)

要论小众输入法，RIME 中州韵输入引擎绝对是绕不开的话题。站内已经有数篇文章推介它，但本文希望更近一步，介绍一个真正能解放 RIME 潜力的项目：[librime-lua](https://github.com/hchunhui/librime-lua)。

简而言之，此项目能让用户用 lua 脚本语言进一步定制输入法。librime-lua 将 librime（即 RIME 后端引擎）提供的 C++ API 以 lua 对象的形式提供，我们能用一种极其简单易学的脚本语言扩展 RIME 的各个工序，实现云拼音、多语言翻译、自动添加空格等等需求。

除了少数 Linux 发行版外，librime-lua 是预置在 RIME 中的默认插件之一，无需额外安装编译。在 RIME 前端对应的用户目录中新建 lua 目录后，就可以在该目录下新建、编写 librime lua 脚本了。导入、配置这些脚本的办法可以参考少数派的以往文章或者[官方文档](https://github.com/hchunhui/librime-lua/wiki/Scripting#%E6%96%B0%E7%89%88-librime-lua)，这里不再赘述。

本文中，我将介绍几个具体的案例以体现 librime lua 强大的扩展能力。

## 自动标点切换和补全

* 脚本地址：[processor.lua](https://github.com/mirtlecn/rime/blob/master/lua/processor.lua) | [使用示例](https://github.com/mirtlecn/rime/blob/aa57089539abf2c26999c1cea5b1f0ffeb043039/cn.schema.yaml#L85-L160)

如果你像我一样频繁混用中英文，还惯用 Markdown 写作的话，短时间内多次切换中英标点想必已经成为家常便饭。不妨直接来看，如果有了 librime lua，我们能做到何种效果：

上面的录制过程中，我全程没有切换中英文模式，也没有切换标点输入模式，由脚本根据已经输入上下文判断，进而改变、补全要上屏的标点：

* 中文后中文标点；
* 输入英文、数字后，部分标点、按键自动变为英文，数字后的英文直接上屏：例如输入网址时，先打了 `https`​，那么后面的冒号、斜杠、点号都会被调整为 ASCII 字符，直到网址输入完毕；
* 对于固定搭配的标点，此脚本还可以为你自动补全。例如 Markdown 的图片插入语法：`![]()`​，当输入到第二个字符 `[`​ 时，脚本会将全部语法符号全部补全。

本例脚本的功能可以总结为：根据情况对同样的按键做不同的处理。这用到了 `lua_processor`​ 的能力。一个输入法引擎，吃进去的是按键，吐出来的是汉字，RIME 将其分为几道工序。processor 是第一道工序，负责处理按键事件，或者直接放行，或者直接拦截，或者触发其他事件。下面两行是本脚本的主函数：

```
function P.func( key, env )
end
```

用户每有一次按键事件都会触发上面的函数，向其传入一个 key 参数，其中含有本次按键的键值、是否为组合键等信息。因此，本例的脚本抽象下来只有两步：

* 比对本次按键`string.char( key.keycode )`​是否为设定的标点符号；
* 根据之前的输入`context.commit_history:latest_text()`​的类型处理按键。

## 生成、记录英文候选词

* 脚本地址：[parrot_translator.lua](https://github.com/mirtlecn/rime/blob/master/lua/parrot_translator.lua) | [使用示例](https://github.com/mirtlecn/rime/blob/master/cn.schema.yaml)

展示完 lua_processor，我们再来看看 lua_translator，在这道工序中，输入法的编码部分会被转换为候选词。这个接口允许我们动态生成候选词。

举例来说，很多人都有记录英文新词便于下次输入的需求，特别是概念炒作和营销风行的科技领域，每天都有生造的亦或是组合而来的人造词面世。借助本例中的脚本，我们仅需在中文模式下，输入一次这些词汇，后续便可以享受词汇联想的便捷。 

下面动图中，脚本自动记录了生词 `GPT-4o`​：

​![](assets/1730988751543-20241107221231-bjtbvpx.gif)​

含有空格的词组也不在话下，比如 `HarmonyOS NEXT`​：

​![](assets/1730988751864-20241107221231-tzzf1m2.gif)​

和第一节中的脚本类似，这个脚本主函数也很简单：

```
function echo.func( inp, seg, env )
end
```

​`inp`​ 参数即为编码。脚本是通过特殊符号（上图为 `~`​）触发记录功能的，因而将这个符号编码删除特殊符号就能得到要生成的候选词。其次要解决的问题是如何要生成的候选词被「记住」，得益于 librime lua 提供的 Memory 对象，这一点也非常容易：

```
env.mem = Memory( env.engine, Schema( schema_name ) ) -- 新建一个 Memory 对象
yield( Phrase( env.mem, 'echo', seg.start, seg._end, dictentry ):toCandidate() ) -- 利用 Memory 对象新建候选
```

我们不需要和真正的词典文件打交道，Memory 对象提供了完整的词典检索、写入、删除等能力，只需用 Phrase 对象即可解决所有问题，用户选中该候选后，RIME 将其存储在动态词典中。

## 笔画、部首、音调筛词

* [脚本地址](https://github.com/mirtlecn/rime-radical-pinyin/blob/master/lua/search.lua) | [文档](https://github.com/mirtlecn/rime-radical-pinyin/blob/master/search.lua.md) | [用例](https://github.com/iDvel/rime-ice/blob/main/rime_ice.schema.yaml)

对于拼音用户来说，Fcitx5 小企鹅输入法有一个用了就回不去的功能——部件筛词：用户可以在输入拼音串后，再输入反引号作为引导符，接着输入部首的拼音，就能置顶对应的候选。

举个例子，我想要打汉字`锰`​，默认情况下输入拼音 `meng`​ 后，它的排序非常靠后，但我们知道`锰`​字的左侧是金字旁，接着输入金字旁的拼音，即 `` meng`jin ``​ 后，锰就会被筛到第一页（图中为双拼编码）。

​![](assets/1730988751889-20241107221231-mq6f6fa.webp)​

同样，借助 librime lua，我们可以把这种简易、无需学习成本的辅码实现出来，并且青出于蓝而胜于蓝。比如说搜索拼音为 `jin`​，但后面的部件念 `jin`​ 的候选：

​![](assets/1730988751949-20241107221231-exf60w8.webp)​

或者不用部件亦或者是笔画，直接用音调来筛选候选，比方说查看念`lǔ`​的字：

​![](assets/1730988752029-20241107221232-uqdc2sc.webp)​

这个能力用到了 lua_filter 接口。filter 是 RIME 输入引擎的最后一道工序，由 translator 产生的候选词在此处被进一步筛选。本脚本的主函数为：

```
function f.func( input, env )
  for cand in input:iter() do
  end
end
```

​`input:iter()`​代表所有将要上屏的候选词，它们都会经过在这个 for 循环。而所谓辅码筛选，可以从两个角度去实现：

要么把辅码产生的候选和已有的候选做比照，如果匹配，就上屏这个候选，反之就直接丢掉；脚本里 dict_init 和 dict_match 函数就是做这个的；

要么把候选对应和辅码和已有的辅码做比照，匹配则上屏，这也是脚本的 reverse_lookup 函数的作用。

## 英文前后自动添加空格

* 脚本地址：[en_spacer.lua](https://github.com/mirtlecn/rime/blob/master/lua/en_spacer.lua) | [用例](https://github.com/mirtlecn/rime/blob/master/cn.schema.yaml)

正如之前提到过的，filter 是 RIME 引擎的最后一道工序，因而衍生出另外一种用法：在循环中对已有的候选做最后的微调，比如修改候选文字、注释、大小写等。一个典型的例子就是 RIME 自身的繁简转换功能，词典中的简体候选被 filter 引擎遍历后一个个转换为繁体，从而实现了简入繁出。

基于类似的原理，本例脚本实现了英文前后自动添加空格的效果，参看下图，注意，我全程没有手动输入任何空格：

​![](assets/1730988752067-20241107221232-bysomam.gif)​

如果你观察得比较仔细，可以看到空格实际上被加在了候选词的前面。整个脚本起到该作用的是：

```
cand = cand:to_shadow_candidate( 'en_spacer', cand.text:gsub( '.*', ' %1' ), cand.comment )
```

​`cand`​ 候选在上面的语句中被转换为了影子候选（shadow_candidate），让它作为原候选词的「替身」上场，用户选择带空格的候选后，RIME 记录的仍然是原先候选，不会影响用户词库。

此外，本例的脚本能够正确运行，还得益于 librime lua 提供的事件提醒接口：

```
env.commit_notifier = env.engine.context.commit_notifier:connect(
function( ctx ) end )
```

这些接口可以在特定事件发生时，向脚本传递信息，除了本例中的上屏事件，还有选词事件、选项变化事件、按键事件等，它们的存在让脚本更加灵活多变。

## 总结

本文通过四个例子，展示了 librime lua 的四个主要能力：处理按键、生成词汇、筛选候选、修改候选词，还穿插着讲述了一些非常有用的 API。但它的能力不止于此，lua 可以引入其他的库来实现更为复杂的功能，例如 [librime-cloud](https://github.com/hchunhui/librime-cloud) 就借此在 RIME 上实现了云拼音功能；[rime-english](https://github.com/shewer/rime-english) 则是一个几乎完全由 lua 实现的输入方案，内含查词、大小写转换等各种功能。

如果你看了本文有所心动，可以参考 [官方文档](https://github.com/hchunhui/librime-lua/wiki/Scripting)、示例脚本以及 AI 助手折腾出属于自己的精彩。
