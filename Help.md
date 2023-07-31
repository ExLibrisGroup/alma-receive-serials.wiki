## Table of Contents
- [Introduction](#introduction)
- [Search for a PO Line](#search-for-a-po-line)
- [Receiving new items](#receiving-new-items)
  * [Receiving Note](#receiving-note)
  * [Last Item](#last-item)
  * [Item Details](#item-details)
  * [Locations](#locations)

## Introduction

Welcome to the online help for the Alma Receive New Serials app. This app provides an efficient way to receive new items for continuous purchase order lines. The app supports searching for (or navigating to) a continuous PO line, specifying the item details (or filling from the last item), multiple locations, updating the holdings summary, multiple copies, and providing barcodes.

## Search for a PO Line

The process begins with identifying a PO Line you wish to work with. You may navigate to a list of PO Lines (by performing a repository search, for example). You may also use the app to search for a PO Line number, title, or MMS ID. 

![Search for a PO Line](images/search-for-poline.png)

Select the PO Line for which you wish to receive new items, then click _Receive New Item_.

![Select a PO Line](images/select-poline.png)

## Receiving new items

The Receive New Item screen is split into several sections- the receiving note, information about the last received item, the item details, and locations.

### Receiving Note
This section displays the receiving note for the item. If there is no receiving note, the section does not display.

### Last Item
This section shows the title and MMS ID of the bibliographic record and the description of the last item received. There is also the option to fill in the item details from the last item received by clicking the _Fill item template_ button.

### Item Details
The fields available in the item details section are:
* Chronology I
* Chronology J
* Chronology K
* Enumeration A
* Enumeration B
* Enumeration C
* Public Note
* Internal Note 1
* Description

![Item Details](images/item-details.png)

### Locations
You may receive items into one or more locations. Start by selecting the holding record. Then fill in the following fields:
* Item policy (from a list of available item policies)
* Holding summaries (from the 853, 854, 855 and 863, 864, 865 fields of the holding record)
* Copies (number of items to create and receive)
* Barcodes
** Indicate if you wish to provide barcodes or if you would like the system to create them
** If you wish to provide barcodes, fields appear according to the number of copied indicated

You can add additional locations by clicking the _Add location_ button.

![Location](images/location.png)

When you're ready to receive the items, click the _Receive new items_ button. The app will create the new items according to the details provided, receive them in the PO Line, and update the holding records with the new summaries.

![Response](images/response.png)



