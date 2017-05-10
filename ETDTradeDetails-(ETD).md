# ETDTradeDetails (ETD)
The ‘ETDTradeDetails’ section describes a cleared transaction, usually a trade on an exchange but also transactions that are cleared but which are executed anonymously off exchange and registered into clearing.


Name | Usage | Type | Business Rule
:---:|:---:|:---:|:---:
DocumentID | M | Identification-Type |The sender assigns a unique identification to each CpMLDocument with a ‘ETDTradeDetails’ section. For more information, see “CPMLDocument IDs”.`
Document-Usage | M | UsageType | 
SenderID | M | PartyType | 	
ReceiverID | M+C | PartyType | Values:
* If ‘ReceiverRole’ is set to “ClearingBroker”, then this field must be equal to ‘BrokerID’ when ‘AgentType’ is “ClearingBroker” 
* If ‘ReceiverRole’ is set to “ClearingHouse”, then this field must be equal to ‘ClearingHouseID’. •If ‘ReceiverRole’ is set to “Exchange”, then this field must be equal to ‘ClearingRegistrationAgentID’.
* If ‘ReceiverRole’ is set to “Broker”, then this field must be equal to ‘BrokerID’ when ‘AgentType’ is “Broker”.
* If ‘ReceiverRole’ is set to “Trader”, then this field must contain the LEI code of the counterparty to the sender. This is the LEI code of the trader who is the buyer or seller in this cleared transaction.

