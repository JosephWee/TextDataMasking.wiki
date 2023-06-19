## Prerequisites
This project requires knowledge on:
- Visual Studio
- C#
- ASP.NET Core Razor Pages
- ADO.NET
- Microsoft SQL and/or Postgre SQL

For more information on:
- Visual Studio, please visit
  * [https://visualstudio.microsoft.com/vs/compare/](https://visualstudio.microsoft.com/vs/compare/)
  * [https://learn.microsoft.com/en-us/visualstudio/deployment/quickstart-deploy-aspnet-web-app](https://learn.microsoft.com/en-us/visualstudio/deployment/quickstart-deploy-aspnet-web-app)
- C#, please visit [https://learn.microsoft.com/en-us/dotnet/csharp/](https://learn.microsoft.com/en-us/dotnet/csharp/)
- ASP.NET Core Razor Pages, please visit
  * [https://learn.microsoft.com/en-us/aspnet/core/tutorials/razor-pages/razor-pages-start](https://learn.microsoft.com/en-us/aspnet/core/tutorials/razor-pages/razor-pages-start)
  * [https://learn.microsoft.com/en-us/visualstudio/deployment/quickstart-deploy-aspnet-web-app](https://learn.microsoft.com/en-us/visualstudio/deployment/quickstart-deploy-aspnet-web-app)
- ADO.NET, please visit:
  * [https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview)
  * [https://www.npgsql.org/](https://www.npgsql.org/)
- Microsoft SQL, please visit:
  * [https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server)
  * [https://learn.microsoft.com/en-us/sql/sql-server/tutorials-for-sql-server-2016](https://learn.microsoft.com/en-us/sql/sql-server/tutorials-for-sql-server-2016)
  * [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-getting-started-with-the-database-engine](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-getting-started-with-the-database-engine)
- Postgre SQL, please visit:
  * [https://www.postgresql.org/docs/15/tutorial-start.html](https://www.postgresql.org/docs/15/tutorial-start.html)
  * [https://www.postgresql.org/download/products/1-administrationdevelopment-tools/](https://www.postgresql.org/download/products/1-administrationdevelopment-tools/)
  * [https://www.postgresql.org/docs/15/queries.html](https://www.postgresql.org/docs/15/queries.html)



## How it works
The `TextDataMasker` is the class that does all the data masking via the `TextDataMasker.MaskText` static method.
```C#
/// <summary>
/// This is the main method used for text data masking.
/// </summary>
/// <param name="originalText">Text to be masked. Can be Plain Text, HTML, XML or JSON</param>
/// <param name="options">The DataMaskerOptions to use</param>
/// <param name="maskDictionary">The Mask Dictionary to use to use</param>
/// <returns></returns>
public static string MaskText(string originalText, DataMaskerOptions options, MaskDictionary maskDictionary)
```



### DataMaskerOptions
The `DataMaskerOptions` parameter instructs `MaskText` method what to do when certain types of text are encountered.
When all options in the `DataMaskerOptions` parameter is set to __*false*__, `MaskText` method __*tokenize*__ all text without preserving the case.
All symbols, punctuations and whitespace characters are preserved.
```html
Original HTML
<script>
let jsonString = '{ "Id": 12946, "Description": "Some kind of json text" }';
</script>

Masked HTML
<yanyer>
qet nokmafkehf = '{ "aw": 49364, "yijpuembiku": "zilp xukl ra quen jufw" }';
</giqeib>
```



### Options Availiable
There are currently a total of 7 DataMaskerOptions

#### 1) IgnoreAngleBracketedTags
   - Instructs the MaskText method to ignore any HTML and XML tags encountered
```html
<!--Original HTML-->
<div style="position: fixed; top: 10px; right: 10px;">This element is fixed</div>

<!--Masked HTML-->
<div style="position: fixed; top: 10px; right: 10px;">Djar ahonaml og dayik</div>
```


#### 2) IgnoreJsonAttributes
   - Instructs the MaskText method to ignore any JSON attributes encountered
```JSON
Original JSON
{ "id": 1029, "code": "2641D" "price": 12.99, "quantity": 5 }

Masked JSON
{ "id": 4831, "code": "9321A" "price": 23.34, "quantity": 7 }
```


#### 3) IgnoreNumbers
   - Instructs the MaskText method to ignore any numbers encountered
```
Original Text
There are 10 apples in the basket.

Masked Text
Wbilu ico 10 ixccul am sno qovdub.
```


#### 4) IgnoreAlphaNumeric
   - Instructs the MaskText method to ignore any alpha-numeric text encountered
```
Original Text
The model is CT510X.

Masked Text
Wbi nicop am CT510X.
```


#### 5) ProcessCDATA
   - Instructs the MaskText method to process any CDATA encountered
```xml
Original XML
<description><![CDATA[The model is CT510X]]></description>

Masked XML
<description><![CDATA[Wbi nicop am EX629Y]]></description>
```


#### 6) ProcessXmlComments
   - Instructs the MaskText method to process any XML or HTML comments encountered
```xml
Original XML/HTML Comment
<!-- Comments here -->

Masked XML/HTML Comment
<!-- Danlicpd calo -->
```


#### 7) PreserveCase
   - Instructs the MaskText method to preserve any cases encountered
```
Original Text
Sentence lowered CAPITALIZED Title cAmel

Masked Text
Camsimdo maxisof DEMOSOTOYUG Salmo dEnop
```



## DatabaseMasker
The `DatabaseMasker` class is responsible for reading, applying the `MaskText` method and writing to the Database.
There are currently 2 RDBMS (Relational Database Management System) supported:
1) Microsoft SQL
2) Postgre SQL



## Setting Up the Sample Database
The database scripts for setting up the sample database can be found in [/TextDataMasking/TextDataMasking
/DBScripts/](/TextDataMasking/TextDataMasking/DBScripts/):
1) CreateFictionalAddressesMSSQL.sql
2) CreateFictionalAddressesPostgreSql.sql