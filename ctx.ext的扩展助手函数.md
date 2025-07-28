在处理请求时，请求上下文对象中，有一个属性ext，指向助手函数模块。这个对象不是每次请求上下文都初始化的，而是一开始就初始化好的。每次请求上下文的ext属性仅仅是指向它，在处理请求时，你可以使用这里的助手函数。

### ext模块中的函数

| 函数名  | 作用  | 说明  |
|---|---|---|
| extName(filename)  | 解析文件扩展名  | 传递参数filename为名称字串，没有则返回空字符串，正常返回带 . 的字符串，比如 .jpg。 |
| makeName(filename)  | 生成唯一文件名  |  ctx.helper.makeName(filename); <br>默认为时间字符串+随机数：2021-01-01_12-12-23_27789.jpg。|
| readb(filename)  | 读取文件并返回二进制格式的数据。  | 通过Promise封装，可以使用await接收值，类型为Buffer。  |
| ctype(typename)  | 通过扩展名获取MIME类型  | 仅支持常用的网络数据类型，没有则返回空字符串。  |
| aesIv | 获取/设定aes加解密的向量 | ctx.helper.aesIv = '1020203ueyrti39w'; //16个长度的字符 |
| algorithm | 获取/设定aes加解密的算法 | ctx.helper.algorithm = 'sm2'; //16个长度的字符作为密钥 |
| aesEncrypt(data, key, encoding='base64url')  | aes加密  | 默认使用aes-256-cbc加密。 data是字符串，key是32位字符串。|
| aesDecrypt(data, key, encoding='base64url')  | aes解密  | 默认使用aes-256-cbc解密。 data是加密后的字符串，key是32位字符串。 |
| nrand(n, m)  | 返回两个整数之间的随机数  | 示例：nrand(5,100)返回5到100的随机数，包括5但是不包括100。  |
| uuid()  | 返回唯一字符串用于唯一ID  | 支持标准的8-4-4-4-12和短字符串8-2-2-4两种模式。<br>ctx.helper.uuid(true)使用短字符模式。 |
| timestr()  | 字符串格式的时间  | 默认返回年-月-日_时-分-秒，没有空格，方便保存和解析。  |
| sha1(text, encoding='hex')  | 生成hex编码的sha1值  | 可以快速对string生成sha1摘要。默认返回hex编码字符串。可使用第三个参数指定编码，默认为hex。  |
| sha256(text, encoding='hex')  | 生成hex编码的sha256值  | 参数和返回值与sha1相同。  |
| sha512(text, encoding='hex')  | 生成hex编码的sha512值  | 参数和返回值与sha1相同。  |
| md5(text, encoding='hex')  | 生成hex编码的md5值  | 参数和返回值与sha1相同。  |
| sm3(text, encoding='hex') | 生成hex编码的sm3散列值 | 第三个参数可以指定编码，示例：ctx.ext.sm3('12345', 'base64') |
| readFile(filename)  | promise封装的读取文件函数  | 第一个参数为读取文件的路径，第二个为编码，默认为utf8。  |
| writeFile(filename, data)  | promise封装的写入文件函数  | 第一个参数为要写入的文件路径，第二个为数据，类型为string|buffer。第三个为编码，默认为utf8。  |
| hmacsha1(text, key,  encoding='hex')  | 生成HMAC加密校验的sha1值 | 第一个参数为data，第二个参数为key是加密密钥。第三个参数是encoding，默认为hex。  |
| makeId(length = 12) | 生成默认为12位的字符串 | 支持参数指定长度。 |
