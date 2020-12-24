**安卓逆向目录： **
1.文件结构
2.打包安装流程
3.smali语言
4.常用工具
5.反编译与回编译
6.逆向实例

**文件结构：**
 assets 不经过aapt编译的资源文件（[AAPT](https://www.jianshu.com/p/8d691b6bf8b4)）
 lib     .so文件
 META-INF 文件摘要，摘要加密和签名证书文件目录
 CERT.RSA  公钥加密算法描述
 CERT.SF  加密文件，它是密文文件，只有使用私钥配对的公钥才能解密该文。

 res    资源文件目录

 resources.arsc  经过aapt编译过的资源文件
 class.dex     可执行文件
 androidManifest.xml   p配置文件

**打包安装流程**
1.复制APK安装包到data/app目录瞎，解压并扫描安装包，把dex文件(Dalvik字节码)保存到/data/dalvik-cache目录，并data/data目录下创建对应的应用数据目录。





