Haceau.JSON
===
简介
---
这是一个JSON解析器，可以读取JSON格式字符串并将其转换为Dictionary\<string, object>（或List\<object>）。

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

* 使用Haceau.JSON：

        ReadJSON readJSON = new ReadJSON();
        Dictionary\<string, object> JSON = readJSON("{\\"Array\\": [\\"字符串\\", false], \\"number\\": 123, \\"double\\": 999.888, \\"dgfsrfe\\": null}");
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
