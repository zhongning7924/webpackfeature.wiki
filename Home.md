# webpack4.0特性和升级问题
### 一、4.0新特性
1. > Node.js 4 is no longer supported. The source code was upgraded to a higher ECMAScript version.

   node.js4将不在支持，webpack源代码升级到更高的ECMAScript版本
   >Make sure to use node >= 8.9.4 when using #webpack 4 legato.  Older versions will have reduced performance, because we started using newer JS features, which are less optimized in older V8 versions.
   确保使用的node.js版本在8.9.4以上，旧版本的node性能表现不好，因为webpack4.0使用了新的js特性，在老的v8版本中是没有的。
2. > Farewell CommonsChunkPlugin, Hello SplitChunksPlugin

   不再使用CommonsChunkPlugin 插件，使用SplitChunksPlugin
   
  > Webpack 4 shipped with huge improvements to the chunk graph and a new optimization technique for chunk splitting. A new plugin was born in the process of improvements called SplitChunksPlugin. The SplitChunksPlugin automatically identifies modules which should be split by heuristics and splits the chunks. And it has some other great features such as working efficiently on async chunks, and handling vendor splitting with multiple vendor chunks.`

Webpack 4发布了对模块系统的巨大改进，并为模块拆分提供了一种新的优化技术，在改进过程中研发出了一个被称为SplitChunksPlugin的插件。SplitChunksPlugin能够自动识别并且拆分公有模块，此外还有一个更强大特性，例如高效的处理异步模块，复杂公共模块的提取

> By default, shared chunks will be automatically generated for you out of the box in Webpack 4. And it is configurable via _optimize.splitChunks_. The _optimization.runtimeChunk_: true option adds an additional chunk to each entry point containing only the runtime

默认情况下，公共模块将会被自动生成在webpack4中，通过optimize.splitChunks方法配置， optimization.runtimeChunk：true选项为每个仅包含运行时的入口点添加一个附加块。



   