Haceau.JSON
===
简介
---
这是一个JSON解析器，可以读取JSON格式字符串并将其转换为Dictionary\<string, object>（或List\<object>）。

测试
---
以下为README.md中时间的数据

|字符串|运行一次用时|运行一百次用时|
|---|---|---|
|{\"Array\": [\"字符串\", false], \"number\": 123, \"double\": 999.888, \"dgfsrfe\": null}|17 19 19 17 18 24 18 19 19 18(ms)|85 100 88 96 96 114 85 85 80 88(ms)|
|{\"&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Array\":[&nbsp;&nbsp;\"字符串\",&nbsp;false],&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\"number\":&nbsp;&nbsp;&nbsp;\n\n\n\t\r123,&nbsp;\"dgfsrfe\":&nbsp;null}|0 0 0 0 0 0 0 0 0(ms)|54 76 77 90 90 70 56 69 55(ms)|
|[true]|1 1 1 1 1 1 1 1 1(ms)|8 9 16 13 10 8 8 7 9(ms)|
|{\"st\tring\": \"\t\t\\t\u1234\"}|0 0 0 0 0 0 0 0 0(ms)|7 13 7 9 11 8 6 8 9(ms)|

下载
--- 
* Visual Studio：右击项目，选择“管理 NuGet 程序包”。在搜索栏中输入“Haceau.JSON”，搜索，点击最顶部的“Haceau.JSON”并点击安装。

* 命令行：在项目目录下使用命令“dotnet add package Haceau.JSON”。

引用
---
在文件开头加入“using Haceau.JSON”。

使用
---
<h3>读取JSON字符串</h3>

* 创建实例：readJSON \<实例名> = new readJSON();

* 使用Parser方法：\<实例名>.Parser(\<JSON格式字符串>);

* 接收返回值：你的JSON字符串是'{'开头还是'['开头呢？如果是'{'，那么T是Dictionary\<string, object>，否则T是List\<object>。<br>
T \<变量名> = (T)\<使用Parser方法>;

* 使用Dictionary\<string, object>：\<变量名>["\<键>"];

* 使用List\<object>：\<变量名>[索引];

例：<br>
* JSON字符串：

        {\"Array\": [\"字符串\", false], \"number\": 123, \"double\": 999.888, \"dgfsrfe\": null}

* 使用Haceau.JSON.ReadJSON：

        ReadJSON readJSON = new ReadJSON();
        Dictionary<string, object> JSON = readJSON("{\\"Array\\": [\\"字符串\\", false], \\"number\\": 123, \\"double\\": 999.888, \\"dgfsrfe\\": null}");
        Console.WriteLine("{");
        Console.WriteLine("\t\"Array\": [");
        Console.WriteLine($"\t\t\"{((List<object>)obj["Array"])[0]}\",");
        Console.WriteLine($"\t\t{((List<object>)obj["Array"])[1]}");
        Console.WriteLine("\t],");
        Console.WriteLine($"\t\"number\":{obj["number"]},");
        Console.WriteLine($"\t\"double\":{obj["double"]},");
        Console.WriteLine($"\t\"dgfsrfe\":{obj["dgfsrfe"] ?? "null"}");
        Console.WriteLine("}");

* 程序输出：

        {
            "Array": [
                "字符串",
                False
            ],
            "number":123,
            "double":999.888,
            "dgfsrfe":null
        }

<h3>导出JSON字符串</h3>

* 使用Write方法：WriteJSON.Write(\<List（或Dictionary）对象>);

* 接收返回值：string \<变量名> = \<使用Write方法>;

例：<br>

* 使用Haceau.JSON.WriteJSON：

        ReadJSON readJSON = new ReadJSON();
        Dictionary<string, object> JSON = readJSON("{\\"Array\\": [\\"字符串\\", false], \\"number\\": 123, \\"double\\": 999.888, \\"dgfsrfe\\": null}");
        string result = WriteJSON.Write(readJSON.Parser(JSON));
        Console.WriteLine(result);

* 程序输出：

        {"Array":["字符串",False],"number":123,"double":999.888,"dgfsrfe":null}