5.4 TradeConfirmation (CNF)

The TradeConfirmation section describes the commercial aspects of an OTC commodity trade.

The TradeConfirmation section is composed of several subsections. Some sections and fields are mandatory for all uses of the TradeConfirmation section. Other subsections and fields are optional. Their usage depends on the ‘TransactionType’ and the ‘Commodity’, which are defined terms within this standard.


Name
 
Usage
 
Type
 
Business Rule
 


TradeConfirmation: choice within mandatory section

The TradeConfirmation section has two additional attributes: @SchemaVersion and @SchemaRelease. The attributes describe the schema version that was used to create the CpMLDocument. The attributes are mandatory but can be left blank. They are deprecated and are retained for backwards compatibility. 
 

DocumentID
 
M
 
Identification­Type
 
The sender assigns a unique identification to each CpMLDocument with a ‘TradeConfirmation’ section. For more information, see “CPMLDocument IDs”.
 

Document­Usage
 
M
 
UsageType
 
 
 

Sender­ID
 
M
 
PartyType
 
 
 

Receiver­ID
 
M
 
PartyType
 
 
 

Receiver­Role
 
M
 
RoleType
 
 
 

Document­Version
 
M
 
Version­Type
 
 
 

Market
 
C
 
Country­Code­Type
 
Occurrence:

·       If ‘TransactionType’ is not a Financial Transaction and if ‘Commodity’ is set to “Power” or “Gas”, then this field is mandatory.

·       Else, this field must be omitted.
 

Commodity
 
C
 
Energy­Product­Type
 
Occurrence:

·       If ‘TransactionType’ is a Financial Transaction, then this field must be omitted.

·       Else, this field is mandatory.
 

Transaction­Type
 
M
 
Transaction­Type
 
 
 

Delivery­Point­Area
 
C
 
AreaType
 
Occurrence:

·       If ‘TransactionType’ is a Financial Transaction or if ‘Commodity’ is an Emissions Commodity, then this field must be omitted.

·       Else, this field is is mandatory.
 

Buyer­Party
 
M+C
 
PartyType
 
Values:

·       If ‘TransactionType’ is set to “FOR” or “PHYS_INX”, then this field must be the party code of the buyer.

·       If ‘TransactionType’ is set to “FXD_SWP”, then this field must be the party code used for ‘Fixed­PriceInformation/FixedPricePayer’. 

·       If ‘TransactionType’ is set to “FLT_SWP”, then this field must be the greater party code of the two parties to the trade.
 Alphanumeric sorting must be applied, for example, “23X------------2” is greater than “23X------------1”.

·       If ‘TransactionType’ is set to “OPT”, “OPT_PHYS_INX”, “OPT_FIN_INX”, “OPT_FXD_SWP” or “OPT_FLT_SWP”, then this field must be the party code used for ‘OptionHolder’.
 
