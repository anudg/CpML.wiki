5.6	GenericConfirmation (GNF)
The GenericConfirmation section provides a minimal description of a transaction. Its expected use is in provision of a summarised description of products or instruments yet to be modelled in the TradeConfirmation.
Name	Usage	Type	Business Rule
GenericConfirmation: choice within mandatory section
The ‘GenericConfirmation’ section has two additional attributes: @SchemaDescription and @SchemaVersion. The attributes describe which schema version was used to create the CpMLDocument and are used for verification.
The attributes are mandatory but can be left blank. They are deprecated and are retained for backwards compatibility.
Document¬ID	M	Identification-Type	The sender assigns a unique identification to each CpMLDocument with a ‘GenericConfirmation’ section. For more information, see “CPMLDocument IDs”.

Document-Usage	M	Usage¬Type	
SenderID	M	Party¬Type	
ReceiverID	M	PartyType	
Receiver¬Role	M	RoleType	
Document-Version	M	Version¬Type	
Transaction-Type	M	Transaction-Type	
Commodity	C	Index-Commodity-Type	•	If the primary asset class is a commodity, then this field is mandatory.
•	Else, this field must be omitted.
Product¬Name	M	Product¬Name-Type	
Buyer¬Party	M	Party¬Type	Values:
•	If ‘TransactionType’ is set to “FOR”, “FXD_SWP” or “PHYS_INX”, then this field must be the party code of the buyer.
•	If ‘TransactionType’ is set to “FLT_SWP”, then this field must be the greater party code of the two parties to the trade.
Alphanumeric sorting must be applied, for example, “23X------------2” is greater than “23X------------1”.
•	If ‘TransactionType’ is set to “OPT”, “OPT_PHYS_INX”, “OPT_FIN_INX”, “OPT_FXD_SWP” or “OPT_FLT_SWP”, then this field must be the party code used for ‘OptionHolder’.
Seller¬Party	M	Party¬Type	Values:
•	If ‘TransactionType’ is set to “FOR”, “FXD_SWP” or “PHYS_INX”, then this field must be the party code of the seller of the trade.
•	If ‘TransactionType’ is set to “FLT_SWP”, then this field must be the lesser party code of the two parties to the trade. 
Alphanumeric sorting must be applied, for example, “23X------------1” is less than “23X------------2”.
•	If ‘TransactionType’ is set to “OPT” or “OPT_PHYS_INX”, “OPT_FIN_INX”, “OPT_FXD_SWP”, “OPT_FLT_SWP”, then this field must be the party code used for ‘Option¬Writer’.
Currency	M	Currency-Code¬Type	With boolean attribute @UseFractionUnit.
Important: For Financial Transactions this is the settlement currency. 
TradeDate	M	Date¬Type	
TradeTime		Time¬Type	Time expressed in UTC.
Trader¬Name	O	Name¬Type	
Effective¬Date	C	DateType	The earliest of any underlying effective dates where ‘EffectiveDate’ is as defined under ISDA.
Termination-Date	C	DateType	The latest of any underlying termination dates where ‘Termination¬Date’ is as defined under ISDA.
Total¬Volume 	O	Quantity¬Type	The amount in physical units of measure or currency as appropriate and as further defined in the XML choice (‘Total-VolumeUnit’ or ‘TotalAmountCurrency’).
GenericConfirmation/XSD choice: optional section
Total¬Volume-Unit	M+CH	Unit¬Of-Measure¬Type	Used to express the ‘TotalVolume’ as a unit of physical measure for commodity asset classes, for example, Oil.
Total¬Amount-Currency	M+CH	Currency-Code¬Type	Used for non-commodity asset classes to express the notional amount currency.
End of XSD choice
GenericConfirmation/OptionDetails: conditional section
‘OptionDetails’ contains relevant information for options on physical and financial instruments.
Occurrence:
•	If ‘TransactionType’ is set to “OPT”, “OPT_PHYS_INX”, “OPT_FXD_SWP”, “OPT_FLT_SWP” or “OPT_FIN_INX”, then this section is mandatory.
•	Else, the section must be omitted.
Strike¬Price	M	PriceType	
Strike¬Price-Currency	M	Currency-Code¬Type	
Strike¬Price-Per¬Unit¬Of-Measure	O	s30	
Premium-Currency	M	Currency-Code¬Type	
Total¬Premium-Value	M	PriceType	This field must be rounded to 2 decimal places.
Exercise¬Date-Time	M	Clock¬Date-Time¬Type	This must be the only or last exercise date of the option, that is, the expiration date. Must be expressed in UTC.

Exercise¬Time-Zone	O	TimeZone-Offset¬Type	Must be an offset to UTC.
End of OptionDetails 
GenericConfirmation/Attachment: optional section
This section can be used to attach paper confirmations, e.g. a PDF document, to the GenericConfirmation definition. Attachments must be provided in a compressed format. The allowed compression me¬thods are gzip or zip.
Mime¬Type	M	Attachment-Mime¬Type	‘MimeType’ must refer to the MIME type of the compressed document, for example, “application/zip” or “application/x-gzip”. 
Filename	M	Filename¬Type	‘Filename’ must refer to the actual name and type of the uncompressed document, for example, “attachment.pdf”. The file name must contain a supported extension, for example, “.pdf”. 
Document-Description	M	Document-Description-Type	
Attachment-Data	M	base64Binary	An attached file that is encoded in Base64 format. The allowed compression me¬thods are gzip or zip.
Note: It is recom¬men¬ded to compress the attachment before applying Base64 encoding to reduce the overall size of the document.
End of Attachment
End of GenericConfirmation
