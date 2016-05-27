## Converting Documents to PDF using GroupDocs.Conversion for .NET

### GroupDocs.Conversion for .NET Overview
GroupDocs.Conversion for .NET is a standalone PDF API it enables developers to convert any supported format (listed below) to PDF files and vice versa.  One can implement rich capabilities to create PDF files like security settings , water marking etc.  GroupDocs.Conversion for .NET is totally independent library and doesnot require Adobe Acrobat installed on system. Online document conversion with GroupDocs.Conversion is fast and easy. Free version is limited to 3  pages of PDF. 


### Features
Get Html Representations of Documents

Get Image Representations of Documents

View Document in PDF Form

View Document as it is (Original Form)

Perform Transformations

Remove Cache Files

Working with Email Attachments

Adding Custom Fonts

### Supported formats

![promisechains](https://cloud.githubusercontent.com/assets/19569320/15600407/1a1447ee-2403-11e6-809b-2099f5085fd0.png) 


###Integration
GroupDocs.Conversion for .Net can be easily integrated into any type of .Net application either desktop application (windows form based or WPF) or web application either webform based or MVC web application. Converting files to PDF requires just few lines of code. Creating a asp.net webform application and listing all steps to integrate GroupDocs.Conversion for .Net for pdf conversion

1. Create a simple webform application

2. Design your default.aspx code as below by adding two listbox controls for source and target files along with an asp button control in between
![promisechains](https://cloud.githubusercontent.com/assets/19569320/15607652/10180886-242e-11e6-9d5c-387560efea77.png)

3. Double click on the button to add a method in Default.aspx.cs files 

4. Right click on solution and then click on Nuget packages to include GroupDocs.Conversion dll into your project. Search for GroupDocs.Conversion as in image and click on install. It will take bit time upto a minute or two depending on net speed. 
![promisechains](https://cloud.githubusercontent.com/assets/19569320/15607595/7fe04698-242d-11e6-9054-62cce58b923f.png)

5. Open default.aspx.cs file and add the following namepaces

`using GroupDocs.Conversion.Config;`

`using GroupDocs.Conversion.Converter.Option;`

`using GroupDocs.Conversion.Handler;`

`using System.IO;`

6 - Set input and output files path - In case of files on local system at class level of Default.aspx.cs

  `private string storagePath = @"H:\filestoconvert\"; // input files directory`

  `private string outputPath = @"E:\convertedfiles\";`

If hosted script then path can be set by HttpContext.Current.Server.MapPath("~/filesfoldername " + filePath) or  Server.MapPath("~/App_Data/uploads") .....

  `var filepath = HttpContext.Current.Server.MapPath("~/inutfilesfoldername");`

  `private string storagePath = Path.Combine(filepath, fileName);`

In the same way one can set output files path. One can also set files path by getting from client side as user input instead of hard coded in server side code and can put that in session or viewstate for further usage.
 
7 - Loading input files in source list control

When application runs it loads all the files in source list from the storagePath so putting this code in page load

 `if (!Page.IsPostBack) {`

                 DirectoryInfo dinfo = new DirectoryInfo(storagePath);

                 FileInfo[] Files = dinfo.GetFiles("*.*");

                 foreach (FileInfo file in Files) {

                     lstSourceFiles.Items.Add(file.Name); }

             } 


8 - Explanation about conversion

Conversion of a file to pdf is a three step process.

a. ConversionConfig setting for inputfile path and output file path as

`ConversionConfig conversionConfig = new ConversionConfig { OutputPath = outputPath, StoragePath = storagePath };`

Or 

`ConversionConfig conversionConfig = new ConversionConfig (){ OutputPath = outputPath, StoragePath = storagePath };`

b. `ConversionHandler conversionHandler = new ConversionHandler(conversionConfig);`

c. `String convertedDocumentPath = conversionHandler.Convert<string>(inputFile, new PdfSaveOptions { OutputType = OutputType.String });`
              
or Firstly create the PdfSaveOptions object and pass as parameter      
         
      ` PdfSaveOptions saveOptions = new PdfSaveOptions(){OutputType = OutputType.String};`

       `String convertedDocumentPath = conversionHandler.Convert<string>(inputFile, saveOptions);`

During conversion of not supported inputFile conversionHandler.Convert<string> through an exception that file format not supported. In case of supported formats file is converted to PDF with the same name as of input file.

In case of conversion via stream we have to do bit more changes. First two steps are same but bit changes in third step. What stream does is actually read all file data in stream and write as a PDF file for all file formats that may be supported or not. So we have to check first that format is supported or not as 

`  var availableConversions = conversionHandler.GetSaveOptions(Path.GetExtension(inputFile).Replace(".", ""));`

If format not supported then it will through exception and we will catch it. Next step is creating PdfSaveOptions object
                          
`PdfSaveOptions saveOptions = new PdfSaveOptions() {`
                                `ConvertFileType = PdfSaveOptions.PdfFileType.Pdf,`
                                `PageNumber = 1,`
                                `NumPagesToConvert = 1,`
                                `CustomName = Path.GetFileNameWithoutExtension(inputFile),`
                                `OutputType = OutputType.String };`

We have to give CustomName of file otherwise it will generate PDF file with some random numbers 

`var memStream = new MemoryStream(File.ReadAllBytes(storagePath + "" + inputFile));`
                            
`string convertedDocumentPath = conversionHandler.Convert<String>(memStream, saveOptions);`

9 - Define some member variables at class level of Default.aspx.cs below with paths variables

`private string inputFile = string.Empty; `
      
`ConversionConfig conversionConfig = null;`

`ConversionHandler conversionHandler = null;`

`private string convertedDocumentPath = string.Empty; `

10 - Implementation of step 8

As of GUI. We will convert all files listed in source list control to target list control
on convert button click. Here is code explanation

>  protected void btnConvertAll_Click(object sender, EventArgs e) {
> if (lstSourceFiles.Items.Count > 0) //no conversion in case of none of file in source control
>     
> {
>                 
>                 string outputfilename = string.Empty;
>                //loop through all files
>  foreach (ListItem lstItem in lstSourceFiles.Items)
>                 {
>                     inputFile = lstItem.Text;

>                     outputfilename = Path.GetFileNameWithoutExtension(inputFile) + ".pdf";
>                     ListItem item = lstTargetFiles.Items.FindByValue(outputfilename); 
> //check that file already not converted and did not exists in target list control
>                     if (item == null)
>                     {
>                         try
>                         {
>                             
>                               //one way
> //step a create ConversionConfig object with source and target file path 
>  conversionConfig = new ConversionConfig { OutputPath = outputPath, StoragePath = storagePath };
> // step b create ConversionHandler object
>  conversionHandler = new ConversionHandler(conversionConfig);
> //step c convert file to pdf with PdfSaveOptions

>  convertedDocumentPath = conversionHandler.Convert<string>(inputFile, new PdfSaveOptions { OutputType = OutputType.String });
>                               
>                             /* // another way 
>                             conversionConfig = new ConversionConfig()
>                             {
>                                 OutputPath = outputPath,
>                                 StoragePath = storagePath,
>                                 UseCache = false
>                             };


>                             ConversionHandler conversionHandler = new ConversionHandler(conversionConfig);
>                             //check whether file suppoted
>                             var availableConversions = conversionHandler.GetSaveOptions(Path.GetExtension(inputFile).Replace(".", ""));
>                             PdfSaveOptions saveOptions = new PdfSaveOptions()
>                             {
>                                 ConvertFileType = PdfSaveOptions.PdfFileType.Pdf,
>                                 PageNumber = 1,
>                                 NumPagesToConvert = 1,
>                                 CustomName = Path.GetFileNameWithoutExtension(inputFile),
>                                 OutputType = OutputType.String
>                             };
>                             var memStream = new MemoryStream(File.ReadAllBytes(storagePath + "" + inputFile));
>                             convertedDocumentPath = conversionHandler.Convert<String>(memStream, saveOptions);
>                            */
>                             lstTargetFiles.Items.Add(outputfilename);
>                            
>                         }
>                         catch (Exception ex)
>                         {
>                             lblWrongFormat.Text = inputFile + " issue - " + ex.Message;
>                             lblWrongFormat.Visible = true;
>                         }

>                     }
>                     else
>                     {
>                         lblConvStatus.Text = inputFile + " file already converted.";
>                     }
>                 }
>                 lblConvStatus.Text = "Conversion completed.";
>             }
>         }

> }
### Other Resources
In order to learn GroupDocs.Conversion for .NET, you may go through the learning resources:

Docs: http://groupdocs.com/docs/display/conversionnet/Home

Examples: https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-.NET

Videos: https://www.youtube.com/channel/UCNHpIBspxU4tXrOmpsYUXKQ/playlists