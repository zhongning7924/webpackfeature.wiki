# webpack4.0特性和升级问题
 ## 一、4.0新特性
1. > Node.js 4 is no longer supported. The source code was upgraded to a higher ECMAScript version.

    将不在支持 node.js4，webpack源代码升级到更高的ECMAScript版本
   
   > Make sure to use node >= 8.9.4 when using #webpack 4 legato.  Older versions will have reduced performance, 
   because we started using newer JS features, which are less optimized in older V8 versions.
  
     确保使用的node.js版本在8.9.4以上，旧版本的node性能表现不好，因为webpack4.0使用了新的js特性，在老的v8版本中是没有的。
  
2. > Farewell CommonsChunkPlugin, Hello SplitChunksPlugin
   
     不再使用CommonsChunkPlugin 插件，使用SplitChunksPlugin

   > Webpack 4 shipped with huge improvements to the chunk graph and a new optimization technique for chunk 
   splitting. A new plugin was born in the process of improvements called SplitChunksPlugin. The 
   SplitChunksPlugin automatically identifies modules which should be split by heuristics and splits the chunks. 
   And it has some other great features such as working efficiently on async chunks, and handling vendor 
   splitting with multiple vendor chunks.`

     Webpack 4发布了对模块系统的巨大改进，并为模块拆分提供了一种新的优化技术，在改进过程中研发出了一个被称为SplitChunksPlugin的
     插件。SplitChunksPlugin能够自动识别并且拆分公有模块，此外还有一个更强大特性，例如高效的处理异步模块，复杂公共模块的提取。

   > By default, shared chunks will be automatically generated for you out of the box in Webpack 4. And it is 
   configurable via _optimize.splitChunks_. The _optimization.runtimeChunk_: true option adds an additional 
   chunk to each entry point containing only the runtime

     默认情况下，公共模块将会被自动生成在webpack4中，通过optimize.splitChunks方法配置， optimization.runtimeChunk：true
     选项为每个仅包含运行时的入口点添加一个附加块。

3. > WebAssembly Support Out of the Box
  
   WebAssembly是一种新的编码方式，可以在现代的网络浏览器中运行 － 它是一种低级的类汇编语言，具有紧凑的二进制格式，可以接近原生的性能
  运行，并为诸如C / C ++等语言提供一个编译目标，以便它们可以在Web上运行。它也被设计为可以与JavaScript共存，允许两者一起工作。
   Webpack 4现在支持WebAssembly开箱即用。 在Webpack 4中，您可以导入和导出任何本地WebAssembly模块（WebAssembly仅能在异步模块
  中使用）
4. 支持多种模块类型
  * javascript/auto: _（webpack 3 默认值）_ 所有的 JS 模块规范都可用：CommonJS，AMD，ESM
  * javascript/esm：EcmaScript 模块规范，其它的模块规范都不可用 (.mjs 文件的默认值)
  * javascript/dynamic: 仅支持 CommonJS 和 AMD，EcmaScript 模块规范不可用
  * json: JSON 数据，使用 require 和 import 导入 JSON 数据时可用 （.json 文件的默认值）
  * webassembly/experimental: WebAssembly 模块 (.wasm 文件的默认值，目前还是试验阶段）
  * 另外 webpack 支持直接查找 .wasm, .mjs, .js 和 .json 后缀文件
5. mode属性介绍

    webpack在启动时候通过mode属性判断启动模式，mode属性有2个值，development 或 production，每个模式下提供了合理的默认值
     
   ###  production 模式下

     > Small output size.--最小代码输出

     > Fast code at runtime.--最快代码运行时

     > Omitting development-only code. --删除仅在开发模式下的代码

     > Not exposing source code or file paths. --不暴露源代码或者文件路径

     > Easy to use output assets. --易于输出打包文件
     
     ### development 模式下
     
     > Better tooling for in-browser debugging. --更好的浏览器调试工具
      
     > Fast incremental compilation for a fast development cycle.--开发周期下，快速的增量编译
      
     > Better error messages at runtime. --运行时更好的错误提示

6. 不用任何配置构建模块，webpack4 默认项目入口路径 ./src/index.js 默认输出路径 ./dist/main.js

7. cli工具转移到了webpack-cli独立模块，使用时候需要安装 webpack-cli模块

## 2.x升级到4.x方法和问题

1、安装最新的webpack和webpack-cli插件 sudo yarn add webpack &&  yarn add webpack-cli
2、修改启动命令在启动命令后添加  --mode development | production

修改完成后直接启动开发模式发现报错

**q1、** `Error: Cannot find module 'webpack/bin/config-yargs'
    at Function.Module._resolveFilename (module.js:555:15)
    at Function.Module._load (module.js:482:25)
    at Module.require (module.js:604:17)
    at require (internal/module.js:11:18)
    at Object.<anonymous> (/Users/zhongning/learn/adcustomer5/node_modules/webpack-dev-server/bin/webpack-dev-server.js:54:1)
    at Module._compile (module.js:660:30)
    at Object.Module._extensions..js (module.js:671:10)
    at Module.load (module.js:573:32)
    at tryModuleLoad (module.js:513:12)
    at Function.Module._load (module.js:505:3)`

**a1**、根据错误提示找不到那模块，追踪错误是在webpack-dev-server依赖中抛出的，由于我们升级webpack版本不兼容导致报错，安装最新版本即可，模块依赖问题首先考虑升级新版本

**q2、** `TypeError: compilation.mainTemplate.applyPluginsWaterfall is not a function
    at /Users/zhongning/learn/adcustomer5/node_modules/html-webpack-plugin/lib/compiler.js:81:51
    at compile (/Users/zhongning/learn/adcustomer5/node_modules/webpack/lib/Compiler.js:222:11)
    at hooks.afterCompile.callAsync.err (/Users/zhongning/learn/adcustomer5/node_modules/webpack/lib/Compiler.js:470:14)
    at AsyncSeriesHook.eval [as callAsync] (eval at create (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/HookCodeFactory.js:24:12), <anonymous>:15:1)
    at AsyncSeriesHook.lazyCompileHook [as _callAsync] (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/Hook.js:35:21)
    at compilation.seal.err (/Users/zhongning/learn/adcustomer5/node_modules/webpack/lib/Compiler.js:467:30)
    at AsyncSeriesHook.eval [as callAsync] (eval at create (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/HookCodeFactory.js:24:12), <anonymous>:6:1)
    at AsyncSeriesHook.lazyCompileHook [as _callAsync] (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/Hook.js:35:21)
    at hooks.optimizeAssets.callAsync.err (/Users/zhongning/learn/adcustomer5/node_modules/webpack/lib/Compilation.js:957:35)
    at AsyncSeriesHook.eval [as callAsync] (eval at create (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/HookCodeFactory.js:24:12), <anonymous>:6:1)
    at AsyncSeriesHook.lazyCompileHook [as _callAsync] (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/Hook.js:35:21)
    at hooks.optimizeChunkAssets.callAsync.err (/Users/zhongning/learn/adcustomer5/node_modules/webpack/lib/Compilation.js:948:32)
    at _err0 (eval at create (/Users/zhongning/learn/adcustomer5/node_modules/tapable/lib/HookCodeFactory.js:24:12), <anonymous>:11:1)
    at /Users/zhongning/learn/adcustomer5/node_modules/uglifyjs-webpack-plugin/dist/index.js:262:11
    at _class.runTasks (/Users/zhongning/learn/adcustomer5/node_modules/uglifyjs-webpack-plugin/dist/uglify/index.js:63:9)
    at UglifyJsPlugin.optimizeFn (/Users/zhongning/learn/adcustomer5/node_modules/uglifyjs-webpack-plugin/dist/index.js:182:16)`

**a2、** 问题原因[点击查看](https://github.com/jantimon/html-webpack-plugin/issues/841)，我们可以通过安装最新版本依赖解决
    yarn add webpack-contrib/html-webpack-plugin -D

**q3** `ERROR in ./src/index.js
Module build failed: TypeError: Cannot read property 'babel' of undefined
    at Object.module.exports (/Users/zhongning/learn/adcustomer5/node_modules/babel-loader/lib/index.js:103:36)
 @ multi (webpack)-dev-server/client?http://0.0.0.0:8899 webpack/hot/dev-server ./src/index.js`
**a3、** 升级babel-loader版本

## 三、 性能对比

开发模式下3.x. 12s

开发模式下 4.x 控制台打印22s 观察13s

生产模式下 3.x 稳定在28s 

生产模式下4.x 初次构建42s 以后稳定在16s

     






   