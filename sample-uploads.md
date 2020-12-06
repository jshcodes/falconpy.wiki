# sample-uploads
## GetSampleV3
Retrieves the file associated with the given ID (SHA256)

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X-CS-USERUUID__ | header | _string_ | User UUID |
| :ballot_box_with_check: | __ids__ | query | _string_ | The file SHA256. |
| | __password_protected__ | query | _string_ | Flag whether the sample should be zipped and password protected with pass='infected' |
## UploadSampleV3
Upload a file for further cloud analysis. After uploading, call the specific analysis API endpoint.

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X-CS-USERUUID__ | header | _string_ | User UUID |
| :ballot_box_with_check: | __body__ | body | _string_ | Content of the uploaded sample in binary format. For example, use `--data-binary @$FILE_PATH` when using cURL. Max file size: 100 MB.  Accepted file formats:  - Portable executables: `.exe`, `.scr`, `.pif`, `.dll`, `.com`, `.cpl`, etc. - Office documents: `.doc`, `.docx`, `.ppt`, `.pps`, `.pptx`, `.ppsx`, `.xls`, `.xlsx`, `.rtf`, `.pub` - PDF - APK - Executable JAR - Windows script component: `.sct` - Windows shortcut: `.lnk` - Windows help: `.chm` - HTML application: `.hta` - Windows script file: `.wsf` - Javascript: `.js` - Visual Basic: `.vbs`,  `.vbe` - Shockwave Flash: `.swf` - Perl: `.pl` - Powershell: `.ps1`, `.psd1`, `.psm1` - Scalable vector graphics: `.svg` - Python: `.py` - Linux ELF executables - Email files: MIME RFC 822 `.eml`, Outlook `.msg`. |
| :ballot_box_with_check: | __upfile__ | formData | _file_ | The binary file. |
| :ballot_box_with_check: | __file_name__ | query | _string_ | Name of the file. |
| | __comment__ | query | _string_ | A descriptive comment to identify the file for other users. |
| | __is_confidential__ | query | _boolean_ | Defines visibility of this file in Falcon MalQuery, either via the API or the Falcon console.  - `true`: File is only shown to users within your customer account - `false`: File can be seen by other CrowdStrike customers   Default: `true`. |
## DeleteSampleV3
Removes a sample, including file, meta and submissions from the collection

#### Parameters
| <sub><sup>Required</sup></sub> | <sub><sup>Name</sup></sub>  | <sub><sup>Type</sup></sub>  | <sub><sup>Datatype</sup></sub> | <sub><sup>Description</sup></sub> |
| :---: | :---- | :---- | :-------- | :---------- |
| | __X-CS-USERUUID__ | header | _string_ | User UUID |
| :ballot_box_with_check: | __ids__ | query | _string_ | The file SHA256. |
