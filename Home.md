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

  > By default, shared chunks will be automatically generated for you out of the box in Webpack 4. And it is configurable via _optimize.splitChunks_. The _optimization.runtimeChunk_: true option adds an additional chunk to each entry point containing only the runtime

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


    

    
     






   