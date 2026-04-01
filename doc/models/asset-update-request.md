
# Asset Update Request

Update Asset Request

## Structure

`AssetUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RequestId` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | int getRequestId() | setRequestId(int requestId) |
| `IssuerName` | `String` | Optional | Issuer Name<br><br>**Constraints**: *Maximum Length*: `120` | String getIssuerName() | setIssuerName(String issuerName) |
| `FacilityName` | `String` | Optional | Facility Name<br><br>**Constraints**: *Maximum Length*: `100` | String getFacilityName() | setFacilityName(String facilityName) |
| `CusIpNumber` | `String` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` | String getCusIpNumber() | setCusIpNumber(String cusIpNumber) |
| `LinNumber` | `String` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` | String getLinNumber() | setLinNumber(String linNumber) |
| `LoanXid` | `String` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` | String getLoanXid() | setLoanXid(String loanXid) |
| `GlobalCommitment` | `Double` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 1`, `<= 7.922816251426434E+28` | Double getGlobalCommitment() | setGlobalCommitment(Double globalCommitment) |
| `SpreadType` | `String` | Optional | Spread Type<br><br>**Constraints**: *Maximum Length*: `15` | String getSpreadType() | setSpreadType(String spreadType) |
| `Spread` | `Double` | Optional | Spread Value<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSpread() | setSpread(Double spread) |
| `MaturityDate` | `LocalDate` | Optional | Maturity Date | LocalDate getMaturityDate() | setMaturityDate(LocalDate maturityDate) |
| `MarketTradeType` | `String` | Optional | Market Trade Type<br><br>**Constraints**: *Maximum Length*: `4` | String getMarketTradeType() | setMarketTradeType(String marketTradeType) |
| `PrivateFacility` | `Boolean` | Optional | Private Facility Indicator | Boolean getPrivateFacility() | setPrivateFacility(Boolean privateFacility) |
| `Comments` | `String` | Optional | Additional Comments<br><br>**Constraints**: *Maximum Length*: `1000` | String getComments() | setComments(String comments) |
| `Priority` | `String` | Optional | Priority Level<br><br>**Constraints**: *Maximum Length*: `10` | String getPriority() | setPriority(String priority) |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "issuerName": "1-800 Contacts",
  "facilityName": "Term Loan A",
  "cusIpNumber": "123AB45C",
  "linNumber": "123AB45C",
  "loanXid": "123AB45C",
  "globalCommitment": 10000000,
  "spreadType": "LIBOR",
  "spread": 0.14,
  "maturityDate": "2025-05-22",
  "marketTradeType": "PRI",
  "privateFacility": false,
  "comments": "This is a test.",
  "priority": "Normal"
}
```

