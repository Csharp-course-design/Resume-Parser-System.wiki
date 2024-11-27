该部分提供各层所需要的基础服务

其中,    已经包含的基础服务如下

## 包含的基础服务

### `Base64Helper`

- `Base64`编码支持

  - 将文件以`Base64`编码

  - 将文件以`Base64`解码

### `Factory`

- 对象工厂
  - `ResumeFileFactory`简历文件对象工厂,支持将指定路径下的文件生成为简历文件对象
  - `ResumeImfoFactory`简历信息对象工厂,支持将指定格式`Json`格式字符转换为简历信息对象.

### 基于 NPL 的文字分词与关键字提取

通过使用 `OpenNLP` 对传入的文本进行分词

- `Split(string ) -> string[]`
  - 对传入的字符串进行分词
  - 返回分好的所有词语。