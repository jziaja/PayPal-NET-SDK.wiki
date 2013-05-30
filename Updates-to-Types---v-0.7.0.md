#### Deprecated Types and their Equivalents
|**Deprecated Types**             |**Equivalents Types**            |
|:-------------------------------:|:-------------------------------:|
|AmountDetails                    |Details                          |
|Link                             |Links                            |
|SubTransaction                   |RelatedResources                 |
|Resource                         |(Removed)                        |
|                                 |CreditCardHistory(Newly Added)   |
|                                 |HyperSchema(Newly Added)         |
|                                 |Transactions(Newly Added)        |

#### Attributes added/removed/changed from Types
|**Types**                        |**Attributes**                            |**Equivalent**                                           |
|:-------------------------------:|:----------------------------------------:|:-------------------------------------------------------:|
|Address                          |type (string)                             |(Removed)                                                |
|Capture                          |authorizationId (string)                  |(Removed)                                                |
|                                 |description (string)                      |(Removed)                                                |
|CreditCard                       |expire_month (string)                     |expire_month (int)                                       |
|                                 |expire_year (string)                      |expire_year (int)                                        |
|CreditCardToken                  |                                          |last4 (string)(Newly Added)                              |
|                                 |                                          |type (string)(Newly Added)                               |
|                                 |                                          |expire_month (int)(Newly Added)                          |
|                                 |                                          |expire_year (int)(Newly Added)                           |
|PaymentExecution                 |transactions (`List<Amount>`)             |transactions (`List<Transactions>`)                      |
|Refund                           |update_time (string)                      |(Removed)                                                |
|                                 |description (string)                      |(Removed)                                                |
|Transaction                      |related_resources (`List<SubTransaction>`)|related_resources (`List<RelatedResources>`)(Newly Added)|
|                                 |                                          |transactions (`List<Transaction>`)(Newly Added)          |

#### Deprecated API Calls and Equivalent Calls
|**Deprecated Calls**             |**Equivalents Calls**            |
|:-------------------------------:|:-------------------------------:|
|PaymentHistory Payment.Get(..)   |PaymentHistory Payment.List(..)  |
