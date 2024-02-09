
# Activity 1
**Order Details:**
* Order Id: HWMDEMO1000
* Order Status: Created
* Order Items: any two products from catalog.
* Order Items Status: Created

**Customer's Details**
* Customer Name: Mark Tailor
* Shipping Address:
* HotWax Media Inc.
* 136 S MAIN ST #A200
* Salt Lake City, UT, USA
* Zip: 84101
* Phone: 877.736.4080
* Email Address: mark.tailor@hotwaxmedia.com
* Billing Address:
* HotWax Media Inc.
* 136 S MAIN ST #A200
* Salt Lake City, UT, USA
* Zip: 84101
* Phone: 877.736.4080

**Customer's Billing and Shipping Method Details**
* Shipping Method: UPS Ground
* Billing Method: Credit Card - Visa 4111 1111 1111 1111
```xml
<!-- CREATE ORDER -->
<OrderHeader  
    createdBy="mark.tailor" 
    orderDate="2024-02-03 00:00:00.0" 
    orderId="HWMDEMO1000" 
    orderTypeId="SALES_ORDER" 
    productStoreId="9000" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    statusId="ORDER_CREATED"
/> 

<!-- CREATE ORDER-ITEM 1st item -->
<OrderItem 
    changeByUserLoginId="mark.tailor"  
    orderId="HWMDEMO1000" 
    orderItemSeqId="00001" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="Anarkali" 
    quantity="1.000000" 
    statusId="ITEM_CREATED" 
    unitPrice="600.000"
/> 

<!-- CREATE ORDER-ITEM 2nd item -->
<OrderItem 
    changeByUserLoginId="mark.tailor" 
    orderId="HWMDEMO1000" 
    orderItemSeqId="00002" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="G-suit" 
    quantity="1.000000" 
    statusId="ITEM_CREATED" 
    unitPrice="30.000"
/> 

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING PHONE -->
<OrderContactMech 
    contactMechId="10041" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWMDEMO1000"
/> 

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING LOCATION -->
<OrderContactMech 
    contactMechId="10040" 
    contactMechPurposeTypeId="BILLING_LOCATION" 
    orderId="HWMDEMO1000"
/>   

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING LOCATION -->
<OrderContactMech 
    contactMechId="10040" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWMDEMO1000"
/>  

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING PHONE -->
<OrderContactMech 
    contactMechId="10041" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWMDEMO1000"
/>   

<!-- CREATED ORDER-ITEM-SHIP-GROUP FOR SHIPPING LOCATION -->
<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10040" 
    shipGroupSeqId="00001" 
    shipmentMethodTypeId="GROUND"
/> 

<!-- CREATED ORDER-ROLE TO CONNECT WITH ORDER -->
<OrderRole 
    orderId="HWMDEMO1000" 
    partyId="Mk123" 
    roleTypeId="CUSTOMER"
/> 

<!-- CREATED ORDER-PAYMENT-PREFERENCE -->
<OrderPaymentPreference 
    orderId="HWMDEMO1000" 
    orderPaymentPreferenceId="1000" 
    paymentMethodId="10000" 
    paymentMethodTypeId="CREDIT_CARD" 
    statusId="PAYMENT_AUTHORIZED"
/>



```

# Activity 2
**Order Details:**
* Order Id: HWMDEMO1001
* Order Status: Approved
* Order Items: any two products from catalog.
* Order Items Status: Approved

**Customer's Details**
* Customer Name: Mark Tailor
* Shipping Address:
* HotWax Media Inc.
* 136 S MAIN ST #A200
* Salt Lake City, UT,USA
* Zip: 84101
* Phone: 877.736.4080
* Email Address: mark.tailor@hotwaxmedia.com
* Billing Address:
* HotWax Media Inc.
* 136 S MAIN ST #A200
* Salt Lake City, UT, USA
* Zip: 84101
* Phone: 877.736.4080

**Customer's Billing and Shipping Method Details**
* Shipping Method: UPS Ground
* Billing Method: Credit Card - Discover

```xml
<!-- CREATE ORDER -->
<OrderHeader 
    createdBy="mark.tailor" 
    orderDate="2024-02-03 00:00:00.0" 
    orderId="HWMDEMO1001" 
    orderTypeId="SALES_ORDER" 
    productStoreId="9000" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    statusId="ORDER_APPROVED"
/>

<!-- 1ST ORDER-ITEM-APPROVED -->
<OrderItem  
    changeByUserLoginId="mark.tailor"
    orderId="HWMDEMO1001" 
    orderItemSeqId="00001" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="G-suit" 
    quantity="1.000000" 
    statusId="ITEM_APPROVED" 
    unitPrice="30.000"
/>

<!-- 2ND ORDER-ITEM-APPROVED -->
<OrderItem  
    changeByUserLoginId="mark.tailor" 
    orderId="HWMDEMO1001" 
    orderItemSeqId="00002" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="Anarkali" 
    quantity="1.000000" 
    statusId="ITEM_APPROVED" 
    unitPrice="600.000"
/>

<!-- CREATED ORDER-ROLE TO CONNECT WITH ORDER -->
<OrderRole 
    orderId="HWMDEMO1001" 
    partyId="Mk123" 
    roleTypeId="CUSTOMER"
/>

<!-- CREATED ORDER-PAYMENT-PREFERENCE -->
<OrderPaymentPreference 
    orderId="HWMDEMO1001" 
    orderPaymentPreferenceId="1000" 
    paymentMethodId="10010" 
    paymentMethodTypeId="CREDIT_CARD" 
    statusId="PAYMENT_SETTLED"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING PHONE -->
<OrderContactMech 
    contactMechId="10041" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWMDEMO1001"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING LOCATION -->
<OrderContactMech 
    contactMechId="10040" 
    contactMechPurposeTypeId="BILLING_LOCATION" 
    orderId="HWMDEMO1001"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING LOCATION -->
<OrderContactMech 
    contactMechId="10040" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWMDEMO1001"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING PHONE -->
<OrderContactMech 
    contactMechId="10041" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWMDEMO1001"
/>

<!-- CREATED ORDER-ITEM-SHIP-GROUP FOR SHIPPING LOCATION -->
<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10040" 
    shipGroupSeqId="00001" 
    shipmentMethodTypeId="GROUND"
/>

```
# Activity 3
**Order Details**
* Order Id: HWMDEMO1002
* Order Status: Cancelled
* Order Items: any two products from catalog.
* Order Items Status: Cancelled

**Customer's Details**
* Customer Name: Mark Tailor
* Shipping Address:
* HotWax Media Inc.
* 136 S MAIN ST #A200
* Salt Lake City, UT, USA
* Zip: 84101
* Phone: 877.736.4080
* Email Address: mark.tailor@hotwaxmedia.com
* Billing Address:
* HotWax Media Inc.
* 136 S MAIN ST #A200
* Salt Lake City, UT, USA
* Zip: 84101
* Phone: 877.736.4080

**Customer's Billing and Shipping Method Details**
* Shipping Method: FEDEX Ground
* Billing Method: COD

```xml
<!-- CREATE ORDER -->
<OrderHeader 
    createdBy="mark.tailor" 
    orderDate="2024-02-03 00:00:00.0" 
    orderId="HWMDEMO1002" 
    orderTypeId="SALES_ORDER" 
    productStoreId="9000" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    statusId="ORDER_CANCELLED"
/>

<!-- CREATE ORDER-ITEM 1st item -->
<OrderItem 
    changeByUserLoginId="mark.tailor"  
    orderId="HWMDEMO1002" 
    orderItemSeqId="00001" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="Anarkali" 
    quantity="1.000000" 
    statusId="ITEM_CANCELLED" 
    unitPrice="600.000"
/>

<!-- CREATE ORDER-ITEM 2nd item -->
<OrderItem 
    changeByUserLoginId="mark.tailor" 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00002" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="G-suit" 
    quantity="1.000000" 
    statusId="ITEM_CANCELLED" 
    unitPrice="30.000"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING PHONE -->
<OrderContactMech 
    contactMechId="10041" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWMDEMO1002"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING LOCATION -->
<OrderContactMech 
    contactMechId="10040" 
    contactMechPurposeTypeId="BILLING_LOCATION" 
    orderId="HWMDEMO1002"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING LOCATION -->
<OrderContactMech 
    contactMechId="10040" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWMDEMO1002"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING PHONE -->
<OrderContactMech 
    contactMechId="10041" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWMDEMO1002"
/>

<!-- CREATED ORDER-ITEM-SHIP-GROUP FOR SHIPPING LOCATION -->
<OrderItemShipGroup  
    orderId="HWMDEMO1002" 
    carrierPartyId="FEDX" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10040" 
    shipGroupSeqId="00001" 
    shipmentMethodTypeId="GROUND"
/>

<!-- CREATED ORDER-ITEM-SHIP-GROUP-ASSOC FOR SHIPPING LOCATION -->
<OrderItemShipGroupAssoc 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00001" 
    quantity="1.000000" 
    shipGroupSeqId="00001"
/>
<OrderItemShipGroupAssoc 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00002" 
    quantity="1.000000" 
    shipGroupSeqId="00001"
/>

<!-- CREATED ORDER-ROLE TO CONNECT WITH ORDER -->
<OrderRole 
    orderId="HWMDEMO1002" 
    partyId="Mk123" 
    roleTypeId="CUSTOMER"
/>

<!-- CREATED ORDER-PAYMENT-PREFERENCE (FIRSTLY, CREATED PAYMENT METHOD VIA ENTITY ENGINE) -->
<OrderPaymentPreference 
    orderId="HWMDEMO1002" 
    orderPaymentPreferenceId="1000" 
    paymentMethodId="1002" 
    paymentMethodTypeId="CASH" 
    statusId="PAYMENT_NOT_RECEIVED"
/>

```

# Activity 4
**Order Details**
* Order Id: HWMDEMO1003
* Order Status: Completed
* Order Items: any two products from catalog.
* Order Items Status: Completed

**Customer's Details**
* Customer Name: Mark Tailor
* Shipping Address:
* HotWax Media Inc.
* 307 W 200 S
* Suite 4003
* Salt Lake City, UT
* Zip: 84101
* Phone: 888.405.2667
* Email Address: mark.tailor@hotwaxmedia.com
* Billing Address:
* HotWax Media Inc.
* 307 W 200 S
* Suite 4003
* Salt Lake City, UT
* Zip: 84101
* Phone: 888.405.2667

**Customer's Billing and Shipping Method Details**
* Shipping Method: UPS Ground
* Billing Method: Credit Card - AMEX
```xml
<!-- CREATE ORDER -->
<OrderHeader 
    createdBy="mark.tailor" 
    orderDate="2024-02-03 00:00:00.0" 
    orderId="HWMDEMO1003" 
    orderTypeId="SALES_ORDER" 
    productStoreId="9000" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    statusId="ORDER_COMPLETED"
/>

<!-- CREATE ORDER-ITEM 1st item -->
<OrderItem 
    changeByUserLoginId="mark.tailor"  
    orderId="HWMDEMO1003" 
    orderItemSeqId="00001" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="Anarkali" 
    quantity="1.000000" 
    statusId="ITEM_CANCELLED" 
    unitPrice="600.000"
/>

<!-- CREATE ORDER-ITEM 2nd item -->
<OrderItem 
    changeByUserLoginId="mark.tailor" 
    orderId="HWMDEMO1003" 
    orderItemSeqId="00002" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="NewC123" 
    productCategoryId="K-Ethnic" 
    productId="G-suit" 
    quantity="1.000000" 
    statusId="ITEM_CANCELLED" 
    unitPrice="30.000"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING PHONE -->
<OrderContactMech 
    contactMechId="10052" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWMDEMO1003"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR BILLING LOCATION -->
<OrderContactMech 
    contactMechId="10050" 
    contactMechPurposeTypeId="BILLING_LOCATION" 
    orderId="HWMDEMO1003"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING LOCATION -->
<OrderContactMech 
    contactMechId="10050" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWMDEMO1003"
/>

<!-- CREATED ORDER-CONTACT-MECH FOR SHIPPING PHONE -->
<OrderContactMech 
    contactMechId="10052" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWMDEMO1003"
/>

<!-- CREATED ORDER-ITEM-SHIP-GROUP FOR SHIPPING LOCATION -->
<OrderItemShipGroup  
    orderId="HWMDEMO1003" 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10050" 
    shipGroupSeqId="00001" 
    shipmentMethodTypeId="GROUND"
/>

<!-- CREATED ORDER-ROLE TO CONNECT WITH ORDER -->
<OrderRole 
    orderId="HWMDEMO1003" 
    partyId="Mk123" 
    roleTypeId="CUSTOMER"
/>

<!-- CREATED ORDER-PAYMENT-PREFERENCE (FIRSTLY, CREATED PAYMENT METHOD VIA ENTITY ENGINE) -->
<OrderPaymentPreference 
    orderId="HWMDEMO1003" 
    orderPaymentPreferenceId="1000" 
    paymentMethodId="AMEX_01" 
    paymentMethodTypeId="CREDIT_CARD" 
    statusId="PAYMENT_RECEIVED"
/>

```