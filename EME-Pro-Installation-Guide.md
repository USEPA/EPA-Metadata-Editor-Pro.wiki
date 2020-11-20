# Installing EME Pro

## EME Installation Prerequisites:

* ArcGIS Pro 2.6 (or higher)
* EME Pro is compiled as an ArcGIS Pro add-in and managed through Pro's Add-In Manager

## Install Files
Download the latest add-in here:
 https://github.com/USEPA/EPA-Metadata-Editor-Pro/releases.

EME Pro is compiled as an ArcGIS Pro add-in, please refer to [Esri Help](https://pro.arcgis.com/en/pro-app/get-started/manage-add-ins.htm) documentation for installing and managing Pro add-ins. ArcGIS Pro will handle add-in validation and installation after the user double-clicks on the file (.esriAddinX extension).

*Install Security Notices:* Your security and firewall software may filter or flag this add-in as not being digitally signed. While EPA knows this package comes from a trusted source, it was deemed judicious to conduct additional testing. This install package was scanned for risks using Microsoft Defender and Malwarebytes on November 19, 2020. No risks were identified.  

## Installed Components

Once installed, you will find the "EPA Metadata Editor Pro" in ArcGIS Pro Settings >> Options >> Metadata. Verify that this is the selected Metadata style.  This should be verified/changed prior to editing any metadata.

![Metadata Options](https://user-images.githubusercontent.com/5093530/99739235-27b12280-2a81-11eb-986d-424528158115.png)

## The EME Tools Ribbon

The EPA Metadata tools, EMEdb Manager, and edit metadata button have all been incorporated into the ArcGIS Pro ribbon interface. After opening an ArcGIS Pro project, you will find the EME Tools tab at the top level of the ribbon. 

![EME Ribbon](https://user-images.githubusercontent.com/9143887/99742883-b0d05580-2a91-11eb-9642-d64d00eaa3d9.png)

Note – Many of the tools require selection of a target object and are not enabled unless a Catalog View is active, and an object is selected. The Catalog View button is provided as the first button of the EME Tools tab. All of the Metadata Tools can be run on multiple datasets by simply selecting, or dragging and dropping multiple datasets into the gp tool parameters.

### Edit Metadata and Update Thumbnail

**Edit Metadata**
The metadata editor can be accessed by right-clicking the target object and selecting ‘Edit Metadata’ or by selecting an object and using the ‘Edit’ metadata button.  There will be a long list of sections or pages listed in a table of contents on the left, and each page contains potentially many metadata elements that can be edited. At any time, you may save and exit the editor using the "Save" button or exit without saving using the "Exit" button. Every time you save the document, the metadata Last Update date will automatically be set to the current time.

**Update Thumbnail**
The update thumbnail tool allows you to update the metadata thumbnail for selected data layers. To run the tool, select one or many objects from the Catalog View, and then click the button. A notification will appear indicating the path to each object that has an updated metadata thumbnail. Note that this tool can only be run on data layers (feature classes, or shapefiles).

### Metadata Tools

**EPA Upgrade FGDC to ArcGIS and Clean**
Use this tool to upgrade FGDC CSDGM records or clean up ArcGIS format metadata. This tool will check the metadata format and perform a standard FGDC CSDGM-to-ArcGIS upgrade with additional cleanup steps. Cleanup includes copying legacy UUIDs to the ISO-Compliant element and removing all legacy elements. The cleanup process is also compatible with ArcGIS Format records. Metadata is considered upgraded to ArcGIS format if /metadata/mdStanName = ArcGIS Metadata. Users can run this multiple times on records if they are unsure of the format or if legacy elements are present.

**Merge**
This tool replaces the elements in a metadata record with elements from a saved template record. Elements from the template will overwrite their equivalents in the selected record based on the xpath rules provided in GenericTemplateXpathSettings.xml. The provided template (GenericMetadataTemplate_EMEPro.xml) can be used as a custom Set-To-Default tool. Both files are deployed with the python tool. Caution is urged when using this tool.

**Esri Synchronize**
This tool uses Esri's Metadata Synchronizer with additional options available only via python. Please refer to Esri's [arpy Metadata module](https://pro.arcgis.com/en/pro-app/arcpy/metadata/metadata-class.htm) for details.          

**Edit Element**
This tool accepts an XML XPath expression and a text value to update just a single element. If the element does not exist, it will be added. Please be aware that the source metadata will be changed - make a backup copy if necessary. This tool supports multi-select for batch operation.

**Edit Dates**
This tool extends the Edit Element tool and assists with editing the citation date values in ArcGIS Metadata to ease automated refreshes. This tool supports multi-select for batch operation.

**Clear Metadata**
This tool purges all metadata from the target.

**Import Metadata**
This tool first purges all metadata from the target and then performs a clean import of the source metadata. Note that it does not perform an EPA Upgrade or Cleanup and is intended as a supplement to these processes. This tool supports multi-select for batch operation.

**Copy Keywords to Tags**
This tool copies ALL keywords present in the metadata to the Tags section. The tool does not alter the keywords, and any existing 'tags' will be preserved but not duplicated. Note that 'tags' should be empty when creating compliant metadata, but this utility is useful prior to sharing as a web layer.

**Clean Export Metadata**
As Esri metadata export tools perform some transformations when exporting, this tool allows the user to export the target metadata to a standalone XML document as-is, without transformations. 

**Export Metadata to ISO**
This tool streamlines exporting ArcGIS metadata to compliant ISO standards. 

### EME DB Tools
**Update Contacts**
On project load, metadata contacts will be loaded from the local cache, or synced with online contacts if needed. The user can manually sync the metadata contacts using the Update Contacts button.

**EME Database Manager**
This button launches the EME Database Manager that was previously accessible only from the windows start menu. The interface and functionality have not been changed from EME5.

### Navigation

**Catalog View**
This button opens and activates a Catalog Pane

**Toolbox Path**
This is a passive button that simply displays the file path to the python toolbox referenced by the EME Tools.

## Getting Started with EME Pro

### Upgrading Legacy Documents
A logical first step in working with EME Pro is to upgrade any existing metadata documents you wish to edit. Please use the "EPA Upgrade FGDC to ArcGIS" tool that should be found in EME Tools Ribbon. This tool is necessary because the standard Esri upgrade process fails to incorporate embedded UUIDs (even though they use Esri tags) and leaves many legacy FGDC elements in the document that aren't visible in the editor and thus aren't being maintained. New in EME Pro - it also correctly upgrades keyword sections. It will produce a standalone metadata document that we recommend you review thoroughly before you replace your old metadata document. This tool may be run in batch mode, upgrading a whole bunch of documents at once.

### Editing Metadata
In ArcGIS Pro, select an item within a Catalog Pane. There the easiest way to open the metadata editor dialog is to click the "Edit Metadata" button in the EME Tools Ribbon, however you can also right-click the element and select 'Edit Metadata'. If the EME Pro is properly installed and the Stylesheet set to EPA Metadata Editor Pro, you will see an EPA logo displayed prominently at the top of the editing window. There will be a long list of sections or pages listed in a table of contents on the left, and each page contains potentially many metadata elements that can be edited. At any time you may save and exit the editor using the "Save" button, or exit without saving using the "Exit" button. Every time you save the document, the metadata Last Update Date will automatically be set to the current time.

#### Optional Elements
ArcGIS Metadata includes all of the rich complexity of ISO 19115, so there are very many elements you can potentially include in your document, however, the vast majority of them are optional. Please feel free to explore these elements and provide as much information as you feel is appropriate for your end users. ArcGIS Pro includes some basic information about every element, but you may wish to use an online resource such as NOAA's ISO 19115 wiki for more guidance.