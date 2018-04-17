1、在package-json加入依赖：
  dependencies:{
    "jquery" : "^3.2.1"
  }
２.　然后在集成终端执行命令： npm install 
３.　添加webpack静态模块打包器，在build目录下的webpack.base.conf.js里加入：

var webpack = require("webpack")
1
　　４.　在build目录下的webpack.base.conf.js里的module.exports的最后加入：

plugins: [
 new webpack.optimize.CommonsChunkPlugin('common.js'),
 new webpack.ProvidePlugin({
     jQuery: "jquery",
     $: "jquery"
 })
]

　　５.　上面的步骤做完之后，在集成终端执行命令：npm run dev，这样jquery就引入进来了 
　　 
　　６.　使用方式，在src目录下的main.js引入：import $ from ‘jquery’，这个是配置全局的； 
　　　　如果要在单个vue引入的话，可以在vue页面的script里面添加：import $ from ‘jquery’

　　７．引