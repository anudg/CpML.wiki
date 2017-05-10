The GenericConfirmation section provides a minimal description of a transaction. Its expected use is in provision of a summarised description of products or instruments yet to be modelled in the TradeConfirmation.
|Name|Usage|Type|Key/Info|Business Rule|
## [Document Header] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L10)
|Name|Usage|Type||Business Rule|
|GenericConfirmation: choice within mandatory section
The ‘GenericConfirmation’ section has two additional attributes: @SchemaDescription and @SchemaVersion. The attributes describe which schema version was used to create the CpMLDocument and are used for verification.
The attributes are mandatory but can be left blank. They are deprecated and are retained for backwards compatibility.
|
|---|---|---|---|---|
[DocumentID] (../blob/master/v5.3.0/EFET-CoreElements-V4R2.xsd#L9)|M|IdentificationType|Info|When a party receives a Generic Confirmation with an ID unknown to the receiver then the receiver must treat this document as the initial version of a new Generic Confirmation document. Otherwise the receiver must treat this document as an amendment of an already sent Generic Confirmation document (see field “Document Version”).  
[Document Usage](../blob/master/v5.3.0/EFET-CoreElements-V4R2.xsd#L10-L20)|M|UsageType|Info|“Test” or “Live”|
[SenderID](../blob/master/v5.3.0/EFET-CoreElements-V4R2.xsd#L11)|M|PartyType|Info|Party code of Sender
|[ReceiverID](../blob/master/v5.3.0/EFET-CoreElements-V4R2.xsd#L12)|M|PartyType|Info|Party code of Receiver
|[Receiver Role](../blob/master/v5.3.0/EFET-CoreElements-V4R2.xsd#L13)|M|RoleType|Info|Trader role applies if the document is being sent to the other party involved in the trade. Agent role applies if the document is in effect a carbon copy of the main confirmation document.

## [Document Body] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L10)
|Name|Usage|Type|Key/Info|Business Rule|
|---|---|---|---|---|
|[Document Version] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L11)|M|VersionType|Info|The version number is always associated with the Document ID. It is used to distinguish and order the initial Generic Confirmation document and all its amendments over time. A fixed first version number for the initial Generic Confirmation document is not defined (see field “Document ID”).
|[TransactionType] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L12)|M|[Transaction-Type] (../blob/master/v5.3.0/EFET-CoreCmpts-V4R2.xsd#L712)|Key|
|[Commodity] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L13)|C|IndexCommodityType|Key|If the primary asset class is a “Commodity” then this field mandatory; else must be omitted.
|[Product Name] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L14)|M|[ProductNameType] (../blob/master/v5.3.0/EFET-CoreCmpts-V4R2.xsd#L576)|Info
|[Buyer Party] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L15)|M|[PartyType] (../blob/master/v5.3.0/EFET-CoreCmpts-V4R2.xsd#L532)|Key
|[Seller Party] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L16)|M|[PartyType] (../blob/master/v5.3.0/EFET-CoreCmpts-V4R2.xsd#L532)|Key
|[Currency] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L17)|M|CurrencyCodeType|Key|With boolean Attribute “UseFractionUnit” to indicate that “Pence” is used instead of “GBP”. N.B. For Financial Transactions this is the “Settlement Currency”
|[Trade Date] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L18)|M|DateType|Key|This date in UTC.The trade date MUST be the calendar date, not the commodity date. So a trade  truck at 0100hrs on sept 11th should be should have a trade date of 11th even though in the commodity date may still be the 10th. An example is the UK Gas day which runs from D+0 06:00 to D+1 06:00.
|[Trade Time] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L19)|O|TimeType|Info|This time is expressed in UTC.
|[Trader Name] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L20)|O|[NameType](../blob/master/v5.3.0/EFET-CoreCmpts-V4R2.xsd#L496)|Info
|[Effective Date] (../blob/master/v5.3.0/EFET-GNF-V4R2.xsd#L22)|C|DateType|Key|The earliest of any underlying effective dates where “Effective Date” is as defined under ISDA.
