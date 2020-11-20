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

![EME Ribbon](https://user-images.githubusercontent.com/5093530/99740069-110bcb00-2a83-11eb-8a81-f0ffc2d523a1.png)

Note – Many of the tools require selection of a target object and are not enabled unless a Catalog View is active, and an object is selected. The Catalog View button is provided as the first button of the EME Tools tab. All of the Metadata Tools can be run on multiple datasets by simply selecting, or dragging and dropping multiple datasets into the gp tool parameters.

### Utilities

**Update Thumbnail**
The update thumbnail tool allows you to update the metadata thumbnail for selected data layers. To run the tool, select one or many objects from the Catalog View, and then click the button. A notification will appear indicating the path to each object that has an updated metadata thumbnail. Note that this tool can only be run on data layers (feature classes, or shapefiles).

**Copy Keywords to Tags**
This tool copies ALL keywords present in the metadata to the Tags section. The tool does not alter the keywords, and any existing 'tags' will be preserved but not duplicated. Note that 'tags' should be empty when creating compliant metadata, but this utility is useful prior to sharing as a web layer.

### Metadata Tools

**EPA Upgrade FGDC to ArcGIS and Clean**
This tool should be used to upgrade all legacy FGDC CSDGM records to ArcGIS format.  This tool will help align records with the EPA Metadata Technical Specification, ensure that embedded UUIDs are recognized and legacy elements are removed.
Clear Metadata
This tool purges all metadata from the target.
Import Metadata
This tool first purges all metadata from the target and then performs a clean import of the source metadata. Note that it does not perform an EPA Upgrade or Cleanup and is intended as a supplement to these processes. This tool supports multi-select for batch operation.
Clean Export Metadata
As Esri metadata export tools perform some transformations when exporting, this tool allows the user to export the target metadata to a standalone XML document as-is, without transformations. 
Clean Up Metadata
This tool performs several extra cleanup steps including copying legacy UUIDs to the ISO-Compliant element and cleaning up all legacy elements. This tool is recommended for records that have already been upgraded to ArcGIS Metadata. This tool supports multi-select for batch operation.
Save Template Metadata
This tool saves a metadata record as a reusable template by excluding those elements which must be unique in every metadata record, such as title, abstract, unique identifier, etc., leaving those elements that are common across many records.
Edit Element
This tool accepts an XML XPath expression and a text value to update just a single element. If the element does not exist, it will be added. Please be aware that the source metadata will be changed - make a backup copy if necessary. This tool supports multi-select for batch operation.
Edit Dates
This tool extends the Edit Element tool and assists with editing the citation date values in ArcGIS Metadata to ease automated refreshes. This tool supports multi-select for batch operation.
Export Metadata to ISO
This tool streamlines exporting ArcGIS metadata to compliant ISO standards. 
Merge a selected metadata record with a saved template
Merge tool coming soon…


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

