# Landing Page

## createLoadingScreen
     Dependencies: Dom element id to build in, loading graphics url.
     - Create dom element for graphics.
     - Create dom element for text.

## getCategoryData
     Dependencies: API url.
     - Send request to API url.
     - When Data is received, convert data to readable format.
     - Send data to receiveCategoryData

## getProductsData
     Dependencies: API url.
     - Send request to API url.
     - When Data is received, convert data to readable format.
     - Send data to receiveProductsData

## receiveCategoryData
     Dependencies: Formatted data.
     - If data is correct, send it to buildNavBar
     - Else, send data to errorSystem.

## receiveProductsData
     Dependencies: Formatted data.
     - If data is correct, send it to buildProducts
     - Else, send data to errorSystem.

## clearAppData
     Dependencies: Data is send both from recieveCategoryData and receiveProductsData, data is ok.
     - Remove dom elements created by createLoadingScreen.

## buildNavBar
     Dependencies: dom element to build in, 
     - 

## buildProducts
     Dependencies: dom element to build in,
     - 

## errorSystem
     Dependencies: Error data from receiveProductsData and/or receiveCategoryData.
     - Console log the error.

## displayError
     Dependencies: Dom element id to build in, trigger from errorSystem.
     - Create dom element for error text.