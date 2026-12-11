# Data sources

## Sharepoint - Excel file

### Power Query

#### Source

´´´bash

=SharePoint Files("http://company-name.sharepoint.com/sites/folder-name", [ApiVersion=15])

´´´

#### Filter

´´´bash

=Tab.SelectRows(Source, each Text.Contains([Folder Path], "folder-name "))

´´´

#### Navigation steps

* Select file
* Select sheet 

#### Promote headers

´´´bash

=Tab.PromoteHeaders(Sheet1_Sheet,[PromoteAllScalars=true])

´´´

**References**

* [Goodly - Connect Excel / CSV files from SharePoint to Excel or Power BI](https://www.youtube.com/watch?v=ONACyfMvHSw)
* [Pragmatic Works - Automate Power BI from SharePoint Folder: Never Refresh Manually Again!](https://www.youtube.com/watch?v=0aa8MeioS-M)
* [Drop Materialized View - SharePoint to Power BI real time sync](https://www.youtube.com/watch?v=CyXO3u47QZs)