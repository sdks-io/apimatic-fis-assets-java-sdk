
# Asset

Asset

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AssetId` | `Integer` | Optional | Asset ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | Integer getAssetId() | setAssetId(Integer assetId) |
| `IssuerBorrowerId` | `Integer` | Optional | Issuer Borrower ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | Integer getIssuerBorrowerId() | setIssuerBorrowerId(Integer issuerBorrowerId) |
| `IssuerBorrowerName` | `String` | Optional | Issuer Borrower Name<br><br>**Constraints**: *Maximum Length*: `120` | String getIssuerBorrowerName() | setIssuerBorrowerName(String issuerBorrowerName) |
| `IssuerCusip` | `String` | Optional | Issuer Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` | String getIssuerCusip() | setIssuerCusip(String issuerCusip) |
| `IssuerBloombergTicker` | `String` | Optional | Issuer Bloomberg Ticker<br><br>**Constraints**: *Maximum Length*: `24` | String getIssuerBloombergTicker() | setIssuerBloombergTicker(String issuerBloombergTicker) |
| `AssetType` | `String` | Optional | Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` | String getAssetType() | setAssetType(String assetType) |
| `SubAssetType` | `String` | Optional | Sub Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` | String getSubAssetType() | setSubAssetType(String subAssetType) |
| `AssetName` | `String` | Optional | Asset Name<br><br>**Constraints**: *Maximum Length*: `100` | String getAssetName() | setAssetName(String assetName) |
| `Cusip` | `String` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` | String getCusip() | setCusip(String cusip) |
| `Isin` | `String` | Optional | International Securities Identification Number (ISIN) - unique twelve-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `12` | String getIsin() | setIsin(String isin) |
| `Lin` | `String` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` | String getLin() | setLin(String lin) |
| `LoanXId` | `String` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` | String getLoanXId() | setLoanXId(String loanXId) |
| `BloombergId` | `String` | Optional | Bloomberg ID<br><br>**Constraints**: *Maximum Length*: `100` | String getBloombergId() | setBloombergId(String bloombergId) |
| `SedolId` | `String` | Optional | Stock Exchange Daily Official List (SEDOL) ID - seven-character ID code assigned to securities listed on the London Stock Exchange and other UK exchanges<br><br>**Constraints**: *Maximum Length*: `100` | String getSedolId() | setSedolId(String sedolId) |
| `SecurityLevel` | `String` | Optional | Security Level<br><br>**Constraints**: *Maximum Length*: `4` | String getSecurityLevel() | setSecurityLevel(String securityLevel) |
| `SecurityLevelDescription` | `String` | Optional | Security Level Description<br><br>**Constraints**: *Maximum Length*: `100` | String getSecurityLevelDescription() | setSecurityLevelDescription(String securityLevelDescription) |
| `LienType` | `String` | Optional | Lien Type<br><br>**Constraints**: *Maximum Length*: `4` | String getLienType() | setLienType(String lienType) |
| `LienTypeDescription` | `String` | Optional | Lien Type Description<br><br>**Constraints**: *Maximum Length*: `100` | String getLienTypeDescription() | setLienTypeDescription(String lienTypeDescription) |
| `CouponType` | `String` | Optional | Coupon Type<br><br>**Constraints**: *Maximum Length*: `1` | String getCouponType() | setCouponType(String couponType) |
| `CouponTypeDescription` | `String` | Optional | Coupon Type Description<br><br>**Constraints**: *Maximum Length*: `100` | String getCouponTypeDescription() | setCouponTypeDescription(String couponTypeDescription) |
| `InterestRateType` | `String` | Optional | Interest Rate Type<br><br>**Constraints**: *Maximum Length*: `1` | String getInterestRateType() | setInterestRateType(String interestRateType) |
| `InterestRateTypeDescription` | `String` | Optional | Interest Rate Type Description<br><br>**Constraints**: *Maximum Length*: `100` | String getInterestRateTypeDescription() | setInterestRateTypeDescription(String interestRateTypeDescription) |
| `CouponIndex` | `String` | Optional | Coupon Index<br><br>**Constraints**: *Maximum Length*: `2` | String getCouponIndex() | setCouponIndex(String couponIndex) |
| `CouponIndexDescription` | `String` | Optional | Coupon Index Description<br><br>**Constraints**: *Maximum Length*: `100` | String getCouponIndexDescription() | setCouponIndexDescription(String couponIndexDescription) |
| `EffectiveDate` | `LocalDate` | Optional | Effective Date | LocalDate getEffectiveDate() | setEffectiveDate(LocalDate effectiveDate) |
| `IssueDate` | `LocalDate` | Optional | Issue Date | LocalDate getIssueDate() | setIssueDate(LocalDate issueDate) |
| `LiborSpread` | `Double` | Optional | London Interbank Offered Rate (LIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getLiborSpread() | setLiborSpread(Double liborSpread) |
| `PrimeSpread` | `Double` | Optional | Prime Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getPrimeSpread() | setPrimeSpread(Double primeSpread) |
| `EurIborSpread` | `Double` | Optional | Euro Interbank Offered Rate (EURIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getEurIborSpread() | setEurIborSpread(Double eurIborSpread) |
| `StiborSpread` | `Double` | Optional | Stockholm Interbank Offered Rate (STIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getStiborSpread() | setStiborSpread(Double stiborSpread) |
| `FedFundsSpread` | `Double` | Optional | Federal Funds Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getFedFundsSpread() | setFedFundsSpread(Double fedFundsSpread) |
| `SofrSpread` | `Double` | Optional | Secured Overnight Financing Rate (SOFR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSofrSpread() | setSofrSpread(Double sofrSpread) |
| `SonaSpread` | `Double` | Optional | Sterling Overnight Index Average (SONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSonaSpread() | setSonaSpread(Double sonaSpread) |
| `EstrSpread` | `Double` | Optional | Euro Short-Term Rate (ESTR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getEstrSpread() | setEstrSpread(Double estrSpread) |
| `TonaSpread` | `Double` | Optional | Tokyo Overnight Average (TONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getTonaSpread() | setTonaSpread(Double tonaSpread) |
| `SarnSpread` | `Double` | Optional | Swiss Average Rate Overnight (SARN) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSarnSpread() | setSarnSpread(Double sarnSpread) |
| `BsbySpread` | `Double` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getBsbySpread() | setBsbySpread(Double bsbySpread) |
| `LiborFloor` | `Double` | Optional | London Interbank Offered Rate (LIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getLiborFloor() | setLiborFloor(Double liborFloor) |
| `PrimeFloor` | `Double` | Optional | Prime Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getPrimeFloor() | setPrimeFloor(Double primeFloor) |
| `EurIborFloor` | `Double` | Optional | Euro Interbank Offered Rate (EURIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getEurIborFloor() | setEurIborFloor(Double eurIborFloor) |
| `StiborFloor` | `Double` | Optional | Stockholm Interbank Offered Rate (STIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getStiborFloor() | setStiborFloor(Double stiborFloor) |
| `FedFundsFloor` | `Double` | Optional | Federal Funds Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getFedFundsFloor() | setFedFundsFloor(Double fedFundsFloor) |
| `SofrFloor` | `Double` | Optional | Secured Overnight Financing Rate (SOFR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSofrFloor() | setSofrFloor(Double sofrFloor) |
| `SonaFloor` | `Double` | Optional | Sterling Overnight Index Average (SONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSonaFloor() | setSonaFloor(Double sonaFloor) |
| `EstrFloor` | `Double` | Optional | Euro Short-Term Rate (ESTR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getEstrFloor() | setEstrFloor(Double estrFloor) |
| `TonaFloor` | `Double` | Optional | Tokyo Overnight Average (TONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getTonaFloor() | setTonaFloor(Double tonaFloor) |
| `SarnFloor` | `Double` | Optional | Swiss Average Rate Overnight (SARN) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSarnFloor() | setSarnFloor(Double sarnFloor) |
| `BsbyFloor` | `Double` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getBsbyFloor() | setBsbyFloor(Double bsbyFloor) |
| `SofrCurrentSpreadAdjustment` | `Double` | Optional | Secured Overnight Financing Rate (SOFR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSofrCurrentSpreadAdjustment() | setSofrCurrentSpreadAdjustment(Double sofrCurrentSpreadAdjustment) |
| `SonaCurrentSpreadAdjustment` | `Double` | Optional | Sterling Overnight Index Average (SONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSonaCurrentSpreadAdjustment() | setSonaCurrentSpreadAdjustment(Double sonaCurrentSpreadAdjustment) |
| `EstrCurrentSpreadAdjustment` | `Double` | Optional | Euro Short-Term Rate (ESTR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getEstrCurrentSpreadAdjustment() | setEstrCurrentSpreadAdjustment(Double estrCurrentSpreadAdjustment) |
| `TonaCurrentSpreadAdjustment` | `Double` | Optional | Tokyo Overnight Average (TONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getTonaCurrentSpreadAdjustment() | setTonaCurrentSpreadAdjustment(Double tonaCurrentSpreadAdjustment) |
| `SarnCurrentSpreadAdjustment` | `Double` | Optional | Swiss Average Rate Overnight (SARN) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getSarnCurrentSpreadAdjustment() | setSarnCurrentSpreadAdjustment(Double sarnCurrentSpreadAdjustment) |
| `BsbyCurrentSpreadAdjustment` | `Double` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getBsbyCurrentSpreadAdjustment() | setBsbyCurrentSpreadAdjustment(Double bsbyCurrentSpreadAdjustment) |
| `CurrentCoupon` | `Double` | Optional | Current Coupon<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getCurrentCoupon() | setCurrentCoupon(Double currentCoupon) |
| `OriginalCommitmentAmount` | `Double` | Optional | Original Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | Double getOriginalCommitmentAmount() | setOriginalCommitmentAmount(Double originalCommitmentAmount) |
| `GlobalCommitmentAmount` | `Double` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | Double getGlobalCommitmentAmount() | setGlobalCommitmentAmount(Double globalCommitmentAmount) |
| `GlobalFundedAmount` | `Double` | Optional | Global Funded Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | Double getGlobalFundedAmount() | setGlobalFundedAmount(Double globalFundedAmount) |
| `IssuePrice` | `Double` | Optional | Issue Price<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | Double getIssuePrice() | setIssuePrice(Double issuePrice) |
| `Currency` | `String` | Optional | Currency<br><br>**Constraints**: *Maximum Length*: `4` | String getCurrency() | setCurrency(String currency) |
| `MaturityDate` | `LocalDate` | Optional | Maturity Date | LocalDate getMaturityDate() | setMaturityDate(LocalDate maturityDate) |
| `AssetStatus` | `String` | Optional | Asset Status<br><br>**Constraints**: *Maximum Length*: `100` | String getAssetStatus() | setAssetStatus(String assetStatus) |
| `AssetStatusCode` | `String` | Optional | Asset Status Code<br><br>**Constraints**: *Maximum Length*: `4` | String getAssetStatusCode() | setAssetStatusCode(String assetStatusCode) |
| `CountryCode` | `String` | Optional | Country Code<br><br>**Constraints**: *Maximum Length*: `3` | String getCountryCode() | setCountryCode(String countryCode) |
| `CountryName` | `String` | Optional | Country Name<br><br>**Constraints**: *Maximum Length*: `60` | String getCountryName() | setCountryName(String countryName) |
| `FirstPaymentDate` | `LocalDate` | Optional | First Payment Date | LocalDate getFirstPaymentDate() | setFirstPaymentDate(LocalDate firstPaymentDate) |
| `InterestAccrualBeginDate` | `LocalDate` | Optional | Interest Accrual Begin Date | LocalDate getInterestAccrualBeginDate() | setInterestAccrualBeginDate(LocalDate interestAccrualBeginDate) |
| `InterestAccrualMethod` | `String` | Optional | Interest Accrual Method<br><br>**Constraints**: *Maximum Length*: `4` | String getInterestAccrualMethod() | setInterestAccrualMethod(String interestAccrualMethod) |
| `InterestAccrualMethodDescription` | `String` | Optional | Interest Accrual Method Description<br><br>**Constraints**: *Maximum Length*: `100` | String getInterestAccrualMethodDescription() | setInterestAccrualMethodDescription(String interestAccrualMethodDescription) |
| `InterestPaymentPeriod` | `String` | Optional | Interest Payment Period<br><br>**Constraints**: *Maximum Length*: `4` | String getInterestPaymentPeriod() | setInterestPaymentPeriod(String interestPaymentPeriod) |
| `InterestPaymentPeriodDescription` | `String` | Optional | Interest Payment Period Description<br><br>**Constraints**: *Maximum Length*: `100` | String getInterestPaymentPeriodDescription() | setInterestPaymentPeriodDescription(String interestPaymentPeriodDescription) |
| `PikAccrualRate` | `Double` | Optional | Payment In Kind (PIK) Accrual Rate<br><br>**Constraints**: `>= 0`, `<= 1000` | Double getPikAccrualRate() | setPikAccrualRate(Double pikAccrualRate) |
| `BusinessDayRule` | `String` | Optional | Business Day Rule<br><br>**Constraints**: *Maximum Length*: `4` | String getBusinessDayRule() | setBusinessDayRule(String businessDayRule) |
| `BusinessDayRuleDescription` | `String` | Optional | Business Day Rule Description<br><br>**Constraints**: *Maximum Length*: `100` | String getBusinessDayRuleDescription() | setBusinessDayRuleDescription(String businessDayRuleDescription) |
| `IsDefaulted` | `Boolean` | Optional | Is Defaulted | Boolean getIsDefaulted() | setIsDefaulted(Boolean isDefaulted) |
| `DefaultDate` | `LocalDate` | Optional | Default Date | LocalDate getDefaultDate() | setDefaultDate(LocalDate defaultDate) |
| `IsCovenantLite` | `Boolean` | Optional | Is Covenant Lite | Boolean getIsCovenantLite() | setIsCovenantLite(Boolean isCovenantLite) |
| `Is144A` | `Boolean` | Optional | Is 144A | Boolean getIs144A() | setIs144A(Boolean is144A) |
| `IsEomPaying` | `Boolean` | Optional | Is End Of Month Paying | Boolean getIsEomPaying() | setIsEomPaying(Boolean isEomPaying) |

## Example (as JSON)

```json
{
  "assetId": 12345,
  "issuerBorrowerId": 12345,
  "issuerBorrowerName": "Dynegy Holdings Inc",
  "issuerCusip": "12345ABC",
  "issuerBloombergTicker": "AAABBB",
  "assetType": "Facility",
  "subAssetType": "Term Loan",
  "assetName": "Term Loan",
  "isin": "ABC1234EFG^",
  "lin": "ABC1234EFG^",
  "bloombergId": "ABC1234EFG^",
  "sedolId": "ABC1234EFG^",
  "securityLevel": "ABCD",
  "securityLevelDescription": "ABC1234EFG^",
  "lienTypeDescription": "First Lien",
  "couponType": "F",
  "couponTypeDescription": "Fixed",
  "interestRateType": "V",
  "interestRateTypeDescription": "Floating",
  "couponIndex": "PR",
  "couponIndexDescription": "Prime^",
  "effectiveDate": "2025-05-22",
  "issueDate": "2025-05-22",
  "liborSpread": 0.14,
  "primeSpread": 0.14,
  "eurIBORSpread": 0.14,
  "stiborSpread": 0.14,
  "fedFundsSpread": 0.14,
  "sofrSpread": 0.14,
  "sonaSpread": 0.14,
  "estrSpread": 0.14,
  "tonaSpread": 0.14,
  "sarnSpread": 0.14,
  "bsbySpread": 0.14,
  "liborFloor": 0.14,
  "primeFloor": 0.14,
  "eurIborFloor": 0.14,
  "stiborFloor": 0.14,
  "fedFundsFloor": 0.14,
  "sofrFloor": 0.14,
  "sonaFloor": 0.14,
  "estrFloor": 0.14,
  "tonaFloor": 0.14,
  "sarnFloor": 0.14,
  "bsbyFloor": 0.14,
  "sofrCurrentSpreadAdjustment": 0.14,
  "sonaCurrentSpreadAdjustment": 0.14,
  "estrCurrentSpreadAdjustment": 0.14,
  "tonaCurrentSpreadAdjustment": 0.14,
  "sarnCurrentSpreadAdjustment": 0.14,
  "bsbyCurrentSpreadAdjustment": 0.14,
  "currentCoupon": 0.14,
  "originalCommitmentAmount": 0.14,
  "globalCommitmentAmount": 0.14,
  "globalFundedAmount": 0.14,
  "issuePrice": 0.14,
  "currency": "USD",
  "maturityDate": "2025-05-22",
  "assetStatus": "Actively Maintained",
  "assetStatusCode": "A",
  "countryCode": "USA",
  "countryName": "United States of America",
  "firstPaymentDate": "2025-05-22",
  "interestAccrualBeginDate": "2025-05-22",
  "interestAccrualMethod": "A0",
  "interestAccrualMethodDescription": "Actual/360",
  "interestPaymentPeriod": "M001",
  "interestPaymentPeriodDescription": "1 Month",
  "pikAccrualRate": 0.14,
  "businessDayRule": "NBD",
  "businessDayRuleDescription": "Next Business Day",
  "isDefaulted": false,
  "defaultDate": "2025-05-22",
  "isCovenantLite": false,
  "is144A": false,
  "isEOMPaying": false
}
```

