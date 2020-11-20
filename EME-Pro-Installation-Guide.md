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
This tool replaces the elements in a metadata record with elements from a saved 'template' record.  Note that in EME Pro this does not have to be a true 'template' record, but refers to the metadata item that will take precedence in a merge conflict. Elements from the template will overwrite their equivalents in the selected record based on the xpath rules provided in GenericTemplateXpathSettings.xml. The provided template (GenericMetadataTemplate_EMEPro.xml) can be used as a custom Set-To-Default tool and contains many EPA defaults. Both files are deployed with the python tool and toolbox. Caution is urged when using this tool.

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

#### Mandatory Elements
The ArcGIS Pro Metadata Editor provides real-time validation, and the EME Pro has refined that validation to comply with EPA's Metadata Technical Specification. Pages with invalid elements are marked with a red X in the table of contents on the left side of the editing pane. When a problem section is selected, individual validation errors are listed at the top of the editing pane and textboxes are shaded in pink or peach (dropdowns and date elements do not support this coloring). On some pages the problem element will be immediately visible and highlighted, however on some pages the problem element may be hidden in an expandable section. Validation hints are provided for many of these generic messages and will appear as a second message. Both the generic message, and the validation hint will be removed upon fixing the validation error. We continue to look for ways to bring these elements to your attention and make addressing any issues quick and smooth. All EPA Mandatory elements are shaded in a light yellow, but be aware that because of nesting elements, it is possible that some mandatory elements may not be visible at first glance. Please see the validation tips page for EPA's guidance on addressing validation errors.

### Contacts Manager
In EME Pro, the Contacts Manager page can be confusing at first. What it will show are any contacts that are included in the current metadata document, along with any contacts you've saved to your local Contacts file (My Documents\ArcGIS\Descriptions\contacts.xml) by checking the box next to the contact in this pane. EME Pro also provides you with a long list of pre-populated EPA Contacts, which will always appear below the contacts that you've saved. We recommend checking the "save" box next to the EPA contacts you use frequently, this will copy them to your local contacts file and cause them to conveniently appear first in the contacts dropdown throughout the editor. Your local contacts file can then also be shared with colleagues who might be interested in having the same defaults listed prominently in their contacts dropdown. Available contacts can be synced to the EPA's online contacts by clicking the 'Update Contacts' button. This operation is also run each time a Pro project is loaded.

#### _Editing contacts and updating the local contacts file:_
The fact that you can't make edits to contact details in the Contacts Manager pane might be the most confusing aspect of contacts management. If you do wish to make edits to a contact, you must first add them to a metadata document - in any of the various locations (Citation Contacts, Metadata Contacts or Resource Points of Contact). From the "Load a contact" dropdown, select the contact and click the "Load" button. You will now have the ability to edit that contact. If you do so, however, the new entry will appear at the bottom of the list in Contacts Manager, and if it had previously been saved to your local contacts file, it will likely appear to be a duplicate of that previous entry. To replace the old contact with the updated contact, uncheck the "save" checkbox next to the version at the top of the Contacts Manager, and check the "save" checkbox next to the new version at the very bottom. This will update your saved copy, however, it will not update that contact anywhere in existing metadata documents - you will need to go back through any documents with the old version of this contact (including the current document) and remove the old contact and add the new one, making sure to assign an appropriate role code at each point.

### ArcGIS Metadata and the EDG and Data.gov
The EDG should be able to handle ArcGIS Metadata documents just like FGDC CSDGM documents - they may be harvested from the same folders and will have a similar, if not identical, appearance in the EDG. The EDG will perform a transformation on the documents into ISO 19115 so that Data.gov can harvest them - we expect this will improve the fidelity of many key elements and how they appear at Data.gov, as the transformation that occurs today from FGDC CSDGM to ISO on data.gov's servers seems to be problematic.

### ArcGIS Metadata and the EPA GeoPlatform
You should be able to successfully import an ArcGIS Metadata document into an EPA GeoPlatform content item, although we are still working on best practices and some validation inconsistencies. Please let us know if you encounter problems or have questions. Go to Item Details-->Metadata. Click the dropdown and select Edit. Now select 'OPEN' to upload your existing metadata. You will see a check box that says 'Populate metadata with item details' -- this means that the metadata document will be overwritten with the description and other elements from the GeoPlatform content item, which is probably not what you want. It's best to review the description/abstract in both the metadata document and content item and ensure they match before performing the import.
