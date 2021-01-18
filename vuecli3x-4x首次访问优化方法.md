1.NGINX服务器配置：
 ```
http{
   # 开启gzip
    gzip on;
	
    #gizp压缩起点，文件大于1k才进行压缩
    gzip_min_length 1k;
    
    # gzip 压缩级别，1-9，数字越大压缩的越好，也越占用CPU时间
    gzip_comp_level 5;
    
    # 进行压缩的文件类型。
    gzip_types text/plain application/javascript application/x-javascript text/css application/xml text/javascript ;
    
    #nginx对于静态文件的处理模块，开启后会寻找以.gz结尾的文件，直接返回，不会占用cpu进行压缩，如果找不到则不进行压缩
    gzip_static on;
	
    # 是否在http header中添加Vary: Accept-Encoding，建议开启
    gzip_vary on;

    # 设置压缩所需要的缓冲区大小，以4k为单位，如果文件为7k则申请2*4k的缓冲区 
    gzip_buffers 2 4k;

    # 设置gzip压缩针对的HTTP协议版本
    gzip_http_version 1.1;

 }
```

2. vue.config.js配置
下载插件包：
```
 cnpm i compression-webpack-plugin@1.1.12 --save-dev
```
```
const CompressionPlugin = require('compression-webpack-plugin')
module.exports = {
   //设置为false以加速生产环境构建
   productionSourceMap: false,
   //gzip可以将打包后文件的体积压缩很大一部分体积，压缩力度达70%，对于性能优化来说是十分有必要的。
   configureWebpack: {
        plugins: [
            new CompressionPlugin({
                algorithm: 'gzip',
                test: /\.(js|css)$/,         // 匹配文件名
                threshold: 10240,            // 对超过10k的数据压缩
                deleteOriginalAssets: false, // 不删除源文件
                minRatio: 0.8                // 压缩比
            })
        ]
    }
}
```
