Fix 4.0

Fields:

```rust
#[allow(unused_imports)]
use chrono::prelude::*;

#[allow(unused_imports)]
use std::{
    fmt,
    io::{self, Write},
};

#[allow(unused_imports)]
use crate::prelude::*;

#[derive(Debug, PartialEq)]
pub struct Account {
    pub value: char,
}

impl Account {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for Account {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ACCOUNT({})", self.value)
    }
}

impl AsFixMessageField for Account {
    const FIX_KEY: u32 = 1;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Account {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct AdvId {
    pub value: i32,
}

impl AdvId {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for AdvId {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ADV_ID({})", self.value)
    }
}

impl AsFixMessageField for AdvId {
    const FIX_KEY: u32 = 2;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AdvId {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct AdvRefID {
    pub value: i32,
}

impl AdvRefID {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for AdvRefID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ADV_REF_ID({})", self.value)
    }
}

impl AsFixMessageField for AdvRefID {
    const FIX_KEY: u32 = 3;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AdvRefID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum AdvSide {
    Buy,
    Sell,
    Trade,
    Cross,
}

impl fmt::Display for AdvSide {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Buy => "BUY",
                Self::Sell => "SELL",
                Self::Trade => "TRADE",
                Self::Cross => "CROSS",
            }
        )
    }
}

impl AsFixMessageField for AdvSide {
    const FIX_KEY: u32 = 4;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Buy => "B",
                Self::Sell => "S",
                Self::Trade => "T",
                Self::Cross => "X",
            }
        )
    }
}

impl FromFixMessageField for AdvSide {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"B" => Ok(Self::Buy),
            b"S" => Ok(Self::Sell),
            b"T" => Ok(Self::Trade),
            b"X" => Ok(Self::Cross),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum AdvTransType {
    Cancel,
    New,
    Replace,
}

impl fmt::Display for AdvTransType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Cancel => "CANCEL",
                Self::New => "NEW",
                Self::Replace => "REPLACE",
            }
        )
    }
}

impl AsFixMessageField for AdvTransType {
    const FIX_KEY: u32 = 5;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Cancel => "C",
                Self::New => "N",
                Self::Replace => "R",
            }
        )
    }
}

impl FromFixMessageField for AdvTransType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"C" => Ok(Self::Cancel),
            b"N" => Ok(Self::New),
            b"R" => Ok(Self::Replace),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct AvgPx {
    pub value: f64,
}

impl AvgPx {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for AvgPx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "AVG_PX({})", self.value)
    }
}

impl AsFixMessageField for AvgPx {
    const FIX_KEY: u32 = 6;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AvgPx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct BeginSeqNo {
    pub value: i32,
}

impl BeginSeqNo {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for BeginSeqNo {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "BEGIN_SEQ_NO({})", self.value)
    }
}

impl AsFixMessageField for BeginSeqNo {
    const FIX_KEY: u32 = 7;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for BeginSeqNo {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ClOrdID {
    pub value: char,
}

impl ClOrdID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for ClOrdID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "CL_ORD_ID({})", self.value)
    }
}

impl AsFixMessageField for ClOrdID {
    const FIX_KEY: u32 = 11;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ClOrdID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct Commission {
    pub value: f64,
}

impl Commission {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for Commission {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "COMMISSION({})", self.value)
    }
}

impl AsFixMessageField for Commission {
    const FIX_KEY: u32 = 12;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Commission {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum CommType {
    PerShare,
    Percentage,
    Absolute,
}

impl fmt::Display for CommType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::PerShare => "PER_SHARE",
                Self::Percentage => "PERCENTAGE",
                Self::Absolute => "ABSOLUTE",
            }
        )
    }
}

impl AsFixMessageField for CommType {
    const FIX_KEY: u32 = 13;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::PerShare => "1",
                Self::Percentage => "2",
                Self::Absolute => "3",
            }
        )
    }
}

impl FromFixMessageField for CommType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::PerShare),
            b"2" => Ok(Self::Percentage),
            b"3" => Ok(Self::Absolute),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct CumQty {
    pub value: i32,
}

impl CumQty {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for CumQty {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "CUM_QTY({})", self.value)
    }
}

impl AsFixMessageField for CumQty {
    const FIX_KEY: u32 = 14;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for CumQty {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct Currency {
    pub value: char,
}

impl Currency {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for Currency {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "CURRENCY({})", self.value)
    }
}

impl AsFixMessageField for Currency {
    const FIX_KEY: u32 = 15;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Currency {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct EndSeqNo {
    pub value: i32,
}

impl EndSeqNo {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for EndSeqNo {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "END_SEQ_NO({})", self.value)
    }
}

impl AsFixMessageField for EndSeqNo {
    const FIX_KEY: u32 = 16;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for EndSeqNo {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ExecID {
    pub value: i32,
}

impl ExecID {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for ExecID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "EXEC_ID({})", self.value)
    }
}

impl AsFixMessageField for ExecID {
    const FIX_KEY: u32 = 17;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ExecID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum ExecInst {
    StayOnOfferside,
    NotHeld,
    Work,
    GoAlong,
    OverTheDay,
    Held,
    ParticipateDontInitiate,
    StrictScale,
    TryToScale,
    StayOnBidside,
    NoCross,
    OkToCross,
    CallFirst,
    PercentOfVolume,
    DoNotIncrease,
    DoNotReduce,
    AllOrNone,
    InstitutionsOnly,
    LastPeg,
    MidPricePeg,
    NonNegotiable,
    OpeningPeg,
    MarketPeg,
    PrimaryPeg,
    Suspend,
}

impl fmt::Display for ExecInst {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::StayOnOfferside => "STAY_ON_OFFERSIDE",
                Self::NotHeld => "NOT_HELD",
                Self::Work => "WORK",
                Self::GoAlong => "GO_ALONG",
                Self::OverTheDay => "OVER_THE_DAY",
                Self::Held => "HELD",
                Self::ParticipateDontInitiate => "PARTICIPATE_DONT_INITIATE",
                Self::StrictScale => "STRICT_SCALE",
                Self::TryToScale => "TRY_TO_SCALE",
                Self::StayOnBidside => "STAY_ON_BIDSIDE",
                Self::NoCross => "NO_CROSS",
                Self::OkToCross => "OK_TO_CROSS",
                Self::CallFirst => "CALL_FIRST",
                Self::PercentOfVolume => "PERCENT_OF_VOLUME",
                Self::DoNotIncrease => "DO_NOT_INCREASE",
                Self::DoNotReduce => "DO_NOT_REDUCE",
                Self::AllOrNone => "ALL_OR_NONE",
                Self::InstitutionsOnly => "INSTITUTIONS_ONLY",
                Self::LastPeg => "LAST_PEG",
                Self::MidPricePeg => "MID_PRICE_PEG",
                Self::NonNegotiable => "NON_NEGOTIABLE",
                Self::OpeningPeg => "OPENING_PEG",
                Self::MarketPeg => "MARKET_PEG",
                Self::PrimaryPeg => "PRIMARY_PEG",
                Self::Suspend => "SUSPEND",
            }
        )
    }
}

impl AsFixMessageField for ExecInst {
    const FIX_KEY: u32 = 18;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::StayOnOfferside => "0",
                Self::NotHeld => "1",
                Self::Work => "2",
                Self::GoAlong => "3",
                Self::OverTheDay => "4",
                Self::Held => "5",
                Self::ParticipateDontInitiate => "6",
                Self::StrictScale => "7",
                Self::TryToScale => "8",
                Self::StayOnBidside => "9",
                Self::NoCross => "A",
                Self::OkToCross => "B",
                Self::CallFirst => "C",
                Self::PercentOfVolume => "D",
                Self::DoNotIncrease => "E",
                Self::DoNotReduce => "F",
                Self::AllOrNone => "G",
                Self::InstitutionsOnly => "I",
                Self::LastPeg => "L",
                Self::MidPricePeg => "M",
                Self::NonNegotiable => "N",
                Self::OpeningPeg => "O",
                Self::MarketPeg => "P",
                Self::PrimaryPeg => "R",
                Self::Suspend => "S",
            }
        )
    }
}

impl FromFixMessageField for ExecInst {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::StayOnOfferside),
            b"1" => Ok(Self::NotHeld),
            b"2" => Ok(Self::Work),
            b"3" => Ok(Self::GoAlong),
            b"4" => Ok(Self::OverTheDay),
            b"5" => Ok(Self::Held),
            b"6" => Ok(Self::ParticipateDontInitiate),
            b"7" => Ok(Self::StrictScale),
            b"8" => Ok(Self::TryToScale),
            b"9" => Ok(Self::StayOnBidside),
            b"A" => Ok(Self::NoCross),
            b"B" => Ok(Self::OkToCross),
            b"C" => Ok(Self::CallFirst),
            b"D" => Ok(Self::PercentOfVolume),
            b"E" => Ok(Self::DoNotIncrease),
            b"F" => Ok(Self::DoNotReduce),
            b"G" => Ok(Self::AllOrNone),
            b"I" => Ok(Self::InstitutionsOnly),
            b"L" => Ok(Self::LastPeg),
            b"M" => Ok(Self::MidPricePeg),
            b"N" => Ok(Self::NonNegotiable),
            b"O" => Ok(Self::OpeningPeg),
            b"P" => Ok(Self::MarketPeg),
            b"R" => Ok(Self::PrimaryPeg),
            b"S" => Ok(Self::Suspend),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct ExecRefID {
    pub value: i32,
}

impl ExecRefID {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for ExecRefID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "EXEC_REF_ID({})", self.value)
    }
}

impl AsFixMessageField for ExecRefID {
    const FIX_KEY: u32 = 19;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ExecRefID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum ExecTransType {
    New,
    Cancel,
    Correct,
    Status,
}

impl fmt::Display for ExecTransType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::New => "NEW",
                Self::Cancel => "CANCEL",
                Self::Correct => "CORRECT",
                Self::Status => "STATUS",
            }
        )
    }
}

impl AsFixMessageField for ExecTransType {
    const FIX_KEY: u32 = 20;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::New => "0",
                Self::Cancel => "1",
                Self::Correct => "2",
                Self::Status => "3",
            }
        )
    }
}

impl FromFixMessageField for ExecTransType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::New),
            b"1" => Ok(Self::Cancel),
            b"2" => Ok(Self::Correct),
            b"3" => Ok(Self::Status),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum HandlInst {
    AutomatedExecutionOrderPrivateNoBrokerIntervention,
    AutomatedExecutionOrderPublicBrokerInterventionOk,
    ManualOrderBestExecution,
}

impl fmt::Display for HandlInst {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::AutomatedExecutionOrderPrivateNoBrokerIntervention =>
                    "AUTOMATED_EXECUTION_ORDER_PRIVATE_NO_BROKER_INTERVENTION",
                Self::AutomatedExecutionOrderPublicBrokerInterventionOk =>
                    "AUTOMATED_EXECUTION_ORDER_PUBLIC_BROKER_INTERVENTION_OK",
                Self::ManualOrderBestExecution => "MANUAL_ORDER_BEST_EXECUTION",
            }
        )
    }
}

impl AsFixMessageField for HandlInst {
    const FIX_KEY: u32 = 21;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::AutomatedExecutionOrderPrivateNoBrokerIntervention => "1",
                Self::AutomatedExecutionOrderPublicBrokerInterventionOk => "2",
                Self::ManualOrderBestExecution => "3",
            }
        )
    }
}

impl FromFixMessageField for HandlInst {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::AutomatedExecutionOrderPrivateNoBrokerIntervention),
            b"2" => Ok(Self::AutomatedExecutionOrderPublicBrokerInterventionOk),
            b"3" => Ok(Self::ManualOrderBestExecution),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum IDSource {
    Cusip,
    Sedol,
    Quik,
    IsinNumber,
    RicCode,
}

impl fmt::Display for IDSource {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Cusip => "CUSIP",
                Self::Sedol => "SEDOL",
                Self::Quik => "QUIK",
                Self::IsinNumber => "ISIN_NUMBER",
                Self::RicCode => "RIC_CODE",
            }
        )
    }
}

impl AsFixMessageField for IDSource {
    const FIX_KEY: u32 = 22;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Cusip => "1",
                Self::Sedol => "2",
                Self::Quik => "3",
                Self::IsinNumber => "4",
                Self::RicCode => "5",
            }
        )
    }
}

impl FromFixMessageField for IDSource {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::Cusip),
            b"2" => Ok(Self::Sedol),
            b"3" => Ok(Self::Quik),
            b"4" => Ok(Self::IsinNumber),
            b"5" => Ok(Self::RicCode),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct IOIid {
    pub value: i32,
}

impl IOIid {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for IOIid {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "IO_IID({})", self.value)
    }
}

impl AsFixMessageField for IOIid {
    const FIX_KEY: u32 = 23;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for IOIid {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum IOIOthSvc {
    Autex,
    Bridge,
}

impl fmt::Display for IOIOthSvc {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Autex => "AUTEX",
                Self::Bridge => "BRIDGE",
            }
        )
    }
}

impl AsFixMessageField for IOIOthSvc {
    const FIX_KEY: u32 = 24;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Autex => "A",
                Self::Bridge => "B",
            }
        )
    }
}

impl FromFixMessageField for IOIOthSvc {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"A" => Ok(Self::Autex),
            b"B" => Ok(Self::Bridge),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum IOIQltyInd {
    High,
    Low,
    Medium,
}

impl fmt::Display for IOIQltyInd {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::High => "HIGH",
                Self::Low => "LOW",
                Self::Medium => "MEDIUM",
            }
        )
    }
}

impl AsFixMessageField for IOIQltyInd {
    const FIX_KEY: u32 = 25;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::High => "H",
                Self::Low => "L",
                Self::Medium => "M",
            }
        )
    }
}

impl FromFixMessageField for IOIQltyInd {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"H" => Ok(Self::High),
            b"L" => Ok(Self::Low),
            b"M" => Ok(Self::Medium),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct IOIRefID {
    pub value: i32,
}

impl IOIRefID {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for IOIRefID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "IOI_REF_ID({})", self.value)
    }
}

impl AsFixMessageField for IOIRefID {
    const FIX_KEY: u32 = 26;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for IOIRefID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum IOIShares {
    Large,
    Medium,
    Small,
}

impl fmt::Display for IOIShares {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Large => "LARGE",
                Self::Medium => "MEDIUM",
                Self::Small => "SMALL",
            }
        )
    }
}

impl AsFixMessageField for IOIShares {
    const FIX_KEY: u32 = 27;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Large => "L",
                Self::Medium => "M",
                Self::Small => "S",
            }
        )
    }
}

impl FromFixMessageField for IOIShares {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"L" => Ok(Self::Large),
            b"M" => Ok(Self::Medium),
            b"S" => Ok(Self::Small),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum IOITransType {
    Cancel,
    New,
    Replace,
}

impl fmt::Display for IOITransType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Cancel => "CANCEL",
                Self::New => "NEW",
                Self::Replace => "REPLACE",
            }
        )
    }
}

impl AsFixMessageField for IOITransType {
    const FIX_KEY: u32 = 28;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Cancel => "C",
                Self::New => "N",
                Self::Replace => "R",
            }
        )
    }
}

impl FromFixMessageField for IOITransType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"C" => Ok(Self::Cancel),
            b"N" => Ok(Self::New),
            b"R" => Ok(Self::Replace),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum LastCapacity {
    Agent,
    CrossAsAgent,
    CrossAsPrincipal,
    Principal,
}

impl fmt::Display for LastCapacity {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Agent => "AGENT",
                Self::CrossAsAgent => "CROSS_AS_AGENT",
                Self::CrossAsPrincipal => "CROSS_AS_PRINCIPAL",
                Self::Principal => "PRINCIPAL",
            }
        )
    }
}

impl AsFixMessageField for LastCapacity {
    const FIX_KEY: u32 = 29;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Agent => "1",
                Self::CrossAsAgent => "2",
                Self::CrossAsPrincipal => "3",
                Self::Principal => "4",
            }
        )
    }
}

impl FromFixMessageField for LastCapacity {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::Agent),
            b"2" => Ok(Self::CrossAsAgent),
            b"3" => Ok(Self::CrossAsPrincipal),
            b"4" => Ok(Self::Principal),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct LastMkt {
    pub value: char,
}

impl LastMkt {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for LastMkt {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LAST_MKT({})", self.value)
    }
}

impl AsFixMessageField for LastMkt {
    const FIX_KEY: u32 = 30;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for LastMkt {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct LastPx {
    pub value: f64,
}

impl LastPx {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for LastPx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LAST_PX({})", self.value)
    }
}

impl AsFixMessageField for LastPx {
    const FIX_KEY: u32 = 31;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for LastPx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct LastShares {
    pub value: i32,
}

impl LastShares {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for LastShares {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LAST_SHARES({})", self.value)
    }
}

impl AsFixMessageField for LastShares {
    const FIX_KEY: u32 = 32;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for LastShares {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct LinesOfText {
    pub value: i32,
}

impl LinesOfText {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for LinesOfText {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LINES_OF_TEXT({})", self.value)
    }
}

impl AsFixMessageField for LinesOfText {
    const FIX_KEY: u32 = 33;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for LinesOfText {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct MsgSeqNum {
    pub value: i32,
}

impl MsgSeqNum {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for MsgSeqNum {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "MSG_SEQ_NUM({})", self.value)
    }
}

impl AsFixMessageField for MsgSeqNum {
    const FIX_KEY: u32 = 34;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for MsgSeqNum {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum MsgType {
    Heartbeat,
    TestRequest,
    ResendRequest,
    Reject,
    SequenceReset,
    Logout,
    IndicationOfInterest,
    Advertisement,
    ExecutionReport,
    OrderCancelReject,
    Logon,
    News,
    Email,
    OrderD,
    OrderE,
    OrderCancelRequest,
    OrderCancelReplaceRequest,
    OrderStatusRequest,
    Allocation,
    ListCancelRequest,
    ListExecute,
    ListStatusRequest,
    ListStatus,
    AllocationAck,
    DontKnowTrade,
    QuoteRequest,
    Quote,
}

impl fmt::Display for MsgType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Heartbeat => "HEARTBEAT",
                Self::TestRequest => "TEST_REQUEST",
                Self::ResendRequest => "RESEND_REQUEST",
                Self::Reject => "REJECT",
                Self::SequenceReset => "SEQUENCE_RESET",
                Self::Logout => "LOGOUT",
                Self::IndicationOfInterest => "INDICATION_OF_INTEREST",
                Self::Advertisement => "ADVERTISEMENT",
                Self::ExecutionReport => "EXECUTION_REPORT",
                Self::OrderCancelReject => "ORDER_CANCEL_REJECT",
                Self::Logon => "LOGON",
                Self::News => "NEWS",
                Self::Email => "EMAIL",
                Self::OrderD => "ORDER_D",
                Self::OrderE => "ORDER_E",
                Self::OrderCancelRequest => "ORDER_CANCEL_REQUEST",
                Self::OrderCancelReplaceRequest => "ORDER_CANCEL_REPLACE_REQUEST",
                Self::OrderStatusRequest => "ORDER_STATUS_REQUEST",
                Self::Allocation => "ALLOCATION",
                Self::ListCancelRequest => "LIST_CANCEL_REQUEST",
                Self::ListExecute => "LIST_EXECUTE",
                Self::ListStatusRequest => "LIST_STATUS_REQUEST",
                Self::ListStatus => "LIST_STATUS",
                Self::AllocationAck => "ALLOCATION_ACK",
                Self::DontKnowTrade => "DONT_KNOW_TRADE",
                Self::QuoteRequest => "QUOTE_REQUEST",
                Self::Quote => "QUOTE",
            }
        )
    }
}

impl AsFixMessageField for MsgType {
    const FIX_KEY: u32 = 35;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Heartbeat => "0",
                Self::TestRequest => "1",
                Self::ResendRequest => "2",
                Self::Reject => "3",
                Self::SequenceReset => "4",
                Self::Logout => "5",
                Self::IndicationOfInterest => "6",
                Self::Advertisement => "7",
                Self::ExecutionReport => "8",
                Self::OrderCancelReject => "9",
                Self::Logon => "A",
                Self::News => "B",
                Self::Email => "C",
                Self::OrderD => "D",
                Self::OrderE => "E",
                Self::OrderCancelRequest => "F",
                Self::OrderCancelReplaceRequest => "G",
                Self::OrderStatusRequest => "H",
                Self::Allocation => "J",
                Self::ListCancelRequest => "K",
                Self::ListExecute => "L",
                Self::ListStatusRequest => "M",
                Self::ListStatus => "N",
                Self::AllocationAck => "P",
                Self::DontKnowTrade => "Q",
                Self::QuoteRequest => "R",
                Self::Quote => "S",
            }
        )
    }
}

impl FromFixMessageField for MsgType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::Heartbeat),
            b"1" => Ok(Self::TestRequest),
            b"2" => Ok(Self::ResendRequest),
            b"3" => Ok(Self::Reject),
            b"4" => Ok(Self::SequenceReset),
            b"5" => Ok(Self::Logout),
            b"6" => Ok(Self::IndicationOfInterest),
            b"7" => Ok(Self::Advertisement),
            b"8" => Ok(Self::ExecutionReport),
            b"9" => Ok(Self::OrderCancelReject),
            b"A" => Ok(Self::Logon),
            b"B" => Ok(Self::News),
            b"C" => Ok(Self::Email),
            b"D" => Ok(Self::OrderD),
            b"E" => Ok(Self::OrderE),
            b"F" => Ok(Self::OrderCancelRequest),
            b"G" => Ok(Self::OrderCancelReplaceRequest),
            b"H" => Ok(Self::OrderStatusRequest),
            b"J" => Ok(Self::Allocation),
            b"K" => Ok(Self::ListCancelRequest),
            b"L" => Ok(Self::ListExecute),
            b"M" => Ok(Self::ListStatusRequest),
            b"N" => Ok(Self::ListStatus),
            b"P" => Ok(Self::AllocationAck),
            b"Q" => Ok(Self::DontKnowTrade),
            b"R" => Ok(Self::QuoteRequest),
            b"S" => Ok(Self::Quote),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct NewSeqNo {
    pub value: i32,
}

impl NewSeqNo {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NewSeqNo {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NEW_SEQ_NO({})", self.value)
    }
}

impl AsFixMessageField for NewSeqNo {
    const FIX_KEY: u32 = 36;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NewSeqNo {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OrderID {
    pub value: char,
}

impl OrderID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for OrderID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ORDER_ID({})", self.value)
    }
}

impl AsFixMessageField for OrderID {
    const FIX_KEY: u32 = 37;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OrderID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OrderQty {
    pub value: i32,
}

impl OrderQty {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for OrderQty {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ORDER_QTY({})", self.value)
    }
}

impl AsFixMessageField for OrderQty {
    const FIX_KEY: u32 = 38;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OrderQty {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum OrdStatus {
    New,
    PartiallyFilled,
    Filled,
    DoneForDay,
    Canceled,
    Replaced,
    PendingCancelReplace,
    Stopped,
    Rejected,
    Suspended,
    PendingNew,
    Calculated,
    Expired,
}

impl fmt::Display for OrdStatus {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::New => "NEW",
                Self::PartiallyFilled => "PARTIALLY_FILLED",
                Self::Filled => "FILLED",
                Self::DoneForDay => "DONE_FOR_DAY",
                Self::Canceled => "CANCELED",
                Self::Replaced => "REPLACED",
                Self::PendingCancelReplace => "PENDING_CANCEL_REPLACE",
                Self::Stopped => "STOPPED",
                Self::Rejected => "REJECTED",
                Self::Suspended => "SUSPENDED",
                Self::PendingNew => "PENDING_NEW",
                Self::Calculated => "CALCULATED",
                Self::Expired => "EXPIRED",
            }
        )
    }
}

impl AsFixMessageField for OrdStatus {
    const FIX_KEY: u32 = 39;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::New => "0",
                Self::PartiallyFilled => "1",
                Self::Filled => "2",
                Self::DoneForDay => "3",
                Self::Canceled => "4",
                Self::Replaced => "5",
                Self::PendingCancelReplace => "6",
                Self::Stopped => "7",
                Self::Rejected => "8",
                Self::Suspended => "9",
                Self::PendingNew => "A",
                Self::Calculated => "B",
                Self::Expired => "C",
            }
        )
    }
}

impl FromFixMessageField for OrdStatus {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::New),
            b"1" => Ok(Self::PartiallyFilled),
            b"2" => Ok(Self::Filled),
            b"3" => Ok(Self::DoneForDay),
            b"4" => Ok(Self::Canceled),
            b"5" => Ok(Self::Replaced),
            b"6" => Ok(Self::PendingCancelReplace),
            b"7" => Ok(Self::Stopped),
            b"8" => Ok(Self::Rejected),
            b"9" => Ok(Self::Suspended),
            b"A" => Ok(Self::PendingNew),
            b"B" => Ok(Self::Calculated),
            b"C" => Ok(Self::Expired),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum OrdType {
    Market,
    Limit,
    Stop,
    StopLimit,
    MarketOnClose,
    WithOrWithout,
    LimitOrBetter,
    LimitWithOrWithout,
    OnBasis,
    OnClose,
    LimitOnClose,
    Forex,
    PreviouslyQuoted,
    PreviouslyIndicated,
    Pegged,
}

impl fmt::Display for OrdType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Market => "MARKET",
                Self::Limit => "LIMIT",
                Self::Stop => "STOP",
                Self::StopLimit => "STOP_LIMIT",
                Self::MarketOnClose => "MARKET_ON_CLOSE",
                Self::WithOrWithout => "WITH_OR_WITHOUT",
                Self::LimitOrBetter => "LIMIT_OR_BETTER",
                Self::LimitWithOrWithout => "LIMIT_WITH_OR_WITHOUT",
                Self::OnBasis => "ON_BASIS",
                Self::OnClose => "ON_CLOSE",
                Self::LimitOnClose => "LIMIT_ON_CLOSE",
                Self::Forex => "FOREX",
                Self::PreviouslyQuoted => "PREVIOUSLY_QUOTED",
                Self::PreviouslyIndicated => "PREVIOUSLY_INDICATED",
                Self::Pegged => "PEGGED",
            }
        )
    }
}

impl AsFixMessageField for OrdType {
    const FIX_KEY: u32 = 40;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Market => "1",
                Self::Limit => "2",
                Self::Stop => "3",
                Self::StopLimit => "4",
                Self::MarketOnClose => "5",
                Self::WithOrWithout => "6",
                Self::LimitOrBetter => "7",
                Self::LimitWithOrWithout => "8",
                Self::OnBasis => "9",
                Self::OnClose => "A",
                Self::LimitOnClose => "B",
                Self::Forex => "C",
                Self::PreviouslyQuoted => "D",
                Self::PreviouslyIndicated => "E",
                Self::Pegged => "P",
            }
        )
    }
}

impl FromFixMessageField for OrdType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::Market),
            b"2" => Ok(Self::Limit),
            b"3" => Ok(Self::Stop),
            b"4" => Ok(Self::StopLimit),
            b"5" => Ok(Self::MarketOnClose),
            b"6" => Ok(Self::WithOrWithout),
            b"7" => Ok(Self::LimitOrBetter),
            b"8" => Ok(Self::LimitWithOrWithout),
            b"9" => Ok(Self::OnBasis),
            b"A" => Ok(Self::OnClose),
            b"B" => Ok(Self::LimitOnClose),
            b"C" => Ok(Self::Forex),
            b"D" => Ok(Self::PreviouslyQuoted),
            b"E" => Ok(Self::PreviouslyIndicated),
            b"P" => Ok(Self::Pegged),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct OrigClOrdID {
    pub value: char,
}

impl OrigClOrdID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for OrigClOrdID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ORIG_CL_ORD_ID({})", self.value)
    }
}

impl AsFixMessageField for OrigClOrdID {
    const FIX_KEY: u32 = 41;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OrigClOrdID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OrigTime {
    pub value: chrono::NaiveTime,
}

impl OrigTime {
    pub fn new(value: chrono::NaiveTime) -> Self {
        Self { value }
    }
}

impl fmt::Display for OrigTime {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ORIG_TIME({})", self.value)
    }
}

impl AsFixMessageField for OrigTime {
    const FIX_KEY: u32 = 42;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OrigTime {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum PossDupFlag {
    No,
    Yes,
}

impl fmt::Display for PossDupFlag {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::No => "NO",
                Self::Yes => "YES",
            }
        )
    }
}

impl AsFixMessageField for PossDupFlag {
    const FIX_KEY: u32 = 43;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::No => "N",
                Self::Yes => "Y",
            }
        )
    }
}

impl FromFixMessageField for PossDupFlag {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"N" => Ok(Self::No),
            b"Y" => Ok(Self::Yes),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct Price {
    pub value: f64,
}

impl Price {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for Price {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "PRICE({})", self.value)
    }
}

impl AsFixMessageField for Price {
    const FIX_KEY: u32 = 44;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Price {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct RefSeqNum {
    pub value: i32,
}

impl RefSeqNum {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for RefSeqNum {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "REF_SEQ_NUM({})", self.value)
    }
}

impl AsFixMessageField for RefSeqNum {
    const FIX_KEY: u32 = 45;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for RefSeqNum {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct RelatdSym {
    pub value: char,
}

impl RelatdSym {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for RelatdSym {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "RELATD_SYM({})", self.value)
    }
}

impl AsFixMessageField for RelatdSym {
    const FIX_KEY: u32 = 46;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for RelatdSym {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum Rule80A {
    AgencySingleOrder,
    ProgramOrderNonIndexArbForMemberFirmOrg,
    ProgramOrderIndexArbForMemberFirmOrg,
    IndividualInvestorSingleOrder,
    ProgramOrderIndexArbForIndividualCustomer,
    ProgramOrderNonIndexArbForIndividualCustomer,
    ProgramOrderIndexArbForOtherMember,
    ProgramOrderNonIndexArbForOtherMember,
    ProgramOrderIndexArbForOtherAgency,
    AllOtherOrdersAsAgentForOtherMember,
    ProgramOrderNonIndexArbForOtherAgency,
}

impl fmt::Display for Rule80A {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::AgencySingleOrder => "AGENCY_SINGLE_ORDER",
                Self::ProgramOrderNonIndexArbForMemberFirmOrg =>
                    "PROGRAM_ORDER_NON_INDEX_ARB_FOR_MEMBER_FIRM_ORG",
                Self::ProgramOrderIndexArbForMemberFirmOrg =>
                    "PROGRAM_ORDER_INDEX_ARB_FOR_MEMBER_FIRM_ORG",
                Self::IndividualInvestorSingleOrder => "INDIVIDUAL_INVESTOR_SINGLE_ORDER",
                Self::ProgramOrderIndexArbForIndividualCustomer =>
                    "PROGRAM_ORDER_INDEX_ARB_FOR_INDIVIDUAL_CUSTOMER",
                Self::ProgramOrderNonIndexArbForIndividualCustomer =>
                    "PROGRAM_ORDER_NON_INDEX_ARB_FOR_INDIVIDUAL_CUSTOMER",
                Self::ProgramOrderIndexArbForOtherMember =>
                    "PROGRAM_ORDER_INDEX_ARB_FOR_OTHER_MEMBER",
                Self::ProgramOrderNonIndexArbForOtherMember =>
                    "PROGRAM_ORDER_NON_INDEX_ARB_FOR_OTHER_MEMBER",
                Self::ProgramOrderIndexArbForOtherAgency =>
                    "PROGRAM_ORDER_INDEX_ARB_FOR_OTHER_AGENCY",
                Self::AllOtherOrdersAsAgentForOtherMember =>
                    "ALL_OTHER_ORDERS_AS_AGENT_FOR_OTHER_MEMBER",
                Self::ProgramOrderNonIndexArbForOtherAgency =>
                    "PROGRAM_ORDER_NON_INDEX_ARB_FOR_OTHER_AGENCY",
            }
        )
    }
}

impl AsFixMessageField for Rule80A {
    const FIX_KEY: u32 = 47;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::AgencySingleOrder => "A",
                Self::ProgramOrderNonIndexArbForMemberFirmOrg => "C",
                Self::ProgramOrderIndexArbForMemberFirmOrg => "D",
                Self::IndividualInvestorSingleOrder => "I",
                Self::ProgramOrderIndexArbForIndividualCustomer => "J",
                Self::ProgramOrderNonIndexArbForIndividualCustomer => "K",
                Self::ProgramOrderIndexArbForOtherMember => "M",
                Self::ProgramOrderNonIndexArbForOtherMember => "N",
                Self::ProgramOrderIndexArbForOtherAgency => "U",
                Self::AllOtherOrdersAsAgentForOtherMember => "W",
                Self::ProgramOrderNonIndexArbForOtherAgency => "Y",
            }
        )
    }
}

impl FromFixMessageField for Rule80A {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"A" => Ok(Self::AgencySingleOrder),
            b"C" => Ok(Self::ProgramOrderNonIndexArbForMemberFirmOrg),
            b"D" => Ok(Self::ProgramOrderIndexArbForMemberFirmOrg),
            b"I" => Ok(Self::IndividualInvestorSingleOrder),
            b"J" => Ok(Self::ProgramOrderIndexArbForIndividualCustomer),
            b"K" => Ok(Self::ProgramOrderNonIndexArbForIndividualCustomer),
            b"M" => Ok(Self::ProgramOrderIndexArbForOtherMember),
            b"N" => Ok(Self::ProgramOrderNonIndexArbForOtherMember),
            b"U" => Ok(Self::ProgramOrderIndexArbForOtherAgency),
            b"W" => Ok(Self::AllOtherOrdersAsAgentForOtherMember),
            b"Y" => Ok(Self::ProgramOrderNonIndexArbForOtherAgency),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct SecurityID {
    pub value: char,
}

impl SecurityID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for SecurityID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SECURITY_ID({})", self.value)
    }
}

impl AsFixMessageField for SecurityID {
    const FIX_KEY: u32 = 48;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SecurityID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SenderCompID {
    pub value: char,
}

impl SenderCompID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for SenderCompID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SENDER_COMP_ID({})", self.value)
    }
}

impl AsFixMessageField for SenderCompID {
    const FIX_KEY: u32 = 49;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SenderCompID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SenderSubID {
    pub value: char,
}

impl SenderSubID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for SenderSubID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SENDER_SUB_ID({})", self.value)
    }
}

impl AsFixMessageField for SenderSubID {
    const FIX_KEY: u32 = 50;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SenderSubID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SendingTime {
    pub value: chrono::NaiveTime,
}

impl SendingTime {
    pub fn new(value: chrono::NaiveTime) -> Self {
        Self { value }
    }
}

impl fmt::Display for SendingTime {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SENDING_TIME({})", self.value)
    }
}

impl AsFixMessageField for SendingTime {
    const FIX_KEY: u32 = 52;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SendingTime {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct Shares {
    pub value: i32,
}

impl Shares {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for Shares {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SHARES({})", self.value)
    }
}

impl AsFixMessageField for Shares {
    const FIX_KEY: u32 = 53;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Shares {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum Side {
    Buy,
    Sell,
    BuyMinus,
    SellPlus,
    SellShort,
    SellShortExempt,
}

impl fmt::Display for Side {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Buy => "BUY",
                Self::Sell => "SELL",
                Self::BuyMinus => "BUY_MINUS",
                Self::SellPlus => "SELL_PLUS",
                Self::SellShort => "SELL_SHORT",
                Self::SellShortExempt => "SELL_SHORT_EXEMPT",
            }
        )
    }
}

impl AsFixMessageField for Side {
    const FIX_KEY: u32 = 54;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Buy => "1",
                Self::Sell => "2",
                Self::BuyMinus => "3",
                Self::SellPlus => "4",
                Self::SellShort => "5",
                Self::SellShortExempt => "6",
            }
        )
    }
}

impl FromFixMessageField for Side {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::Buy),
            b"2" => Ok(Self::Sell),
            b"3" => Ok(Self::BuyMinus),
            b"4" => Ok(Self::SellPlus),
            b"5" => Ok(Self::SellShort),
            b"6" => Ok(Self::SellShortExempt),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct Symbol {
    pub value: char,
}

impl Symbol {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for Symbol {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SYMBOL({})", self.value)
    }
}

impl AsFixMessageField for Symbol {
    const FIX_KEY: u32 = 55;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Symbol {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct TargetCompID {
    pub value: char,
}

impl TargetCompID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for TargetCompID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "TARGET_COMP_ID({})", self.value)
    }
}

impl AsFixMessageField for TargetCompID {
    const FIX_KEY: u32 = 56;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for TargetCompID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct TargetSubID {
    pub value: char,
}

impl TargetSubID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for TargetSubID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "TARGET_SUB_ID({})", self.value)
    }
}

impl AsFixMessageField for TargetSubID {
    const FIX_KEY: u32 = 57;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for TargetSubID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct Text {
    pub value: char,
}

impl Text {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for Text {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "TEXT({})", self.value)
    }
}

impl AsFixMessageField for Text {
    const FIX_KEY: u32 = 58;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Text {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum TimeInForce {
    Day,
    GoodTillCancel,
    AtTheOpening,
    ImmediateOrCancel,
    FillOrKill,
    GoodTillCrossing,
    GoodTillDate,
}

impl fmt::Display for TimeInForce {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Day => "DAY",
                Self::GoodTillCancel => "GOOD_TILL_CANCEL",
                Self::AtTheOpening => "AT_THE_OPENING",
                Self::ImmediateOrCancel => "IMMEDIATE_OR_CANCEL",
                Self::FillOrKill => "FILL_OR_KILL",
                Self::GoodTillCrossing => "GOOD_TILL_CROSSING",
                Self::GoodTillDate => "GOOD_TILL_DATE",
            }
        )
    }
}

impl AsFixMessageField for TimeInForce {
    const FIX_KEY: u32 = 59;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Day => "0",
                Self::GoodTillCancel => "1",
                Self::AtTheOpening => "2",
                Self::ImmediateOrCancel => "3",
                Self::FillOrKill => "4",
                Self::GoodTillCrossing => "5",
                Self::GoodTillDate => "6",
            }
        )
    }
}

impl FromFixMessageField for TimeInForce {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::Day),
            b"1" => Ok(Self::GoodTillCancel),
            b"2" => Ok(Self::AtTheOpening),
            b"3" => Ok(Self::ImmediateOrCancel),
            b"4" => Ok(Self::FillOrKill),
            b"5" => Ok(Self::GoodTillCrossing),
            b"6" => Ok(Self::GoodTillDate),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct TransactTime {
    pub value: chrono::NaiveTime,
}

impl TransactTime {
    pub fn new(value: chrono::NaiveTime) -> Self {
        Self { value }
    }
}

impl fmt::Display for TransactTime {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "TRANSACT_TIME({})", self.value)
    }
}

impl AsFixMessageField for TransactTime {
    const FIX_KEY: u32 = 60;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for TransactTime {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum Urgency {
    Normal,
    Flash,
    Background,
}

impl fmt::Display for Urgency {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Normal => "NORMAL",
                Self::Flash => "FLASH",
                Self::Background => "BACKGROUND",
            }
        )
    }
}

impl AsFixMessageField for Urgency {
    const FIX_KEY: u32 = 61;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Normal => "0",
                Self::Flash => "1",
                Self::Background => "2",
            }
        )
    }
}

impl FromFixMessageField for Urgency {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::Normal),
            b"1" => Ok(Self::Flash),
            b"2" => Ok(Self::Background),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct ValidUntilTime {
    pub value: chrono::NaiveTime,
}

impl ValidUntilTime {
    pub fn new(value: chrono::NaiveTime) -> Self {
        Self { value }
    }
}

impl fmt::Display for ValidUntilTime {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "VALID_UNTIL_TIME({})", self.value)
    }
}

impl AsFixMessageField for ValidUntilTime {
    const FIX_KEY: u32 = 62;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ValidUntilTime {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum SettlmntTyp {
    Regular,
    Cash,
    NextDay,
    TPlus2,
    TPlus3,
    TPlus4,
    Future,
    WhenIssued,
    SellersOption,
    TPlus5,
}

impl fmt::Display for SettlmntTyp {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Regular => "REGULAR",
                Self::Cash => "CASH",
                Self::NextDay => "NEXT_DAY",
                Self::TPlus2 => "T_PLUS_2",
                Self::TPlus3 => "T_PLUS_3",
                Self::TPlus4 => "T_PLUS_4",
                Self::Future => "FUTURE",
                Self::WhenIssued => "WHEN_ISSUED",
                Self::SellersOption => "SELLERS_OPTION",
                Self::TPlus5 => "T_PLUS_5",
            }
        )
    }
}

impl AsFixMessageField for SettlmntTyp {
    const FIX_KEY: u32 = 63;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Regular => "0",
                Self::Cash => "1",
                Self::NextDay => "2",
                Self::TPlus2 => "3",
                Self::TPlus3 => "4",
                Self::TPlus4 => "5",
                Self::Future => "6",
                Self::WhenIssued => "7",
                Self::SellersOption => "8",
                Self::TPlus5 => "9",
            }
        )
    }
}

impl FromFixMessageField for SettlmntTyp {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::Regular),
            b"1" => Ok(Self::Cash),
            b"2" => Ok(Self::NextDay),
            b"3" => Ok(Self::TPlus2),
            b"4" => Ok(Self::TPlus3),
            b"5" => Ok(Self::TPlus4),
            b"6" => Ok(Self::Future),
            b"7" => Ok(Self::WhenIssued),
            b"8" => Ok(Self::SellersOption),
            b"9" => Ok(Self::TPlus5),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct FutSettDate {
    pub value: String,
}

impl FutSettDate {
    pub fn new(value: String) -> Self {
        Self { value }
    }
}

impl fmt::Display for FutSettDate {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "FUT_SETT_DATE({})", self.value)
    }
}

impl AsFixMessageField for FutSettDate {
    const FIX_KEY: u32 = 64;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for FutSettDate {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SymbolSfx {
    pub value: char,
}

impl SymbolSfx {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for SymbolSfx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SYMBOL_SFX({})", self.value)
    }
}

impl AsFixMessageField for SymbolSfx {
    const FIX_KEY: u32 = 65;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SymbolSfx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ListID {
    pub value: char,
}

impl ListID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for ListID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LIST_ID({})", self.value)
    }
}

impl AsFixMessageField for ListID {
    const FIX_KEY: u32 = 66;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ListID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ListSeqNo {
    pub value: i32,
}

impl ListSeqNo {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for ListSeqNo {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LIST_SEQ_NO({})", self.value)
    }
}

impl AsFixMessageField for ListSeqNo {
    const FIX_KEY: u32 = 67;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ListSeqNo {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ListNoOrds {
    pub value: i32,
}

impl ListNoOrds {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for ListNoOrds {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LIST_NO_ORDS({})", self.value)
    }
}

impl AsFixMessageField for ListNoOrds {
    const FIX_KEY: u32 = 68;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ListNoOrds {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ListExecInst {
    pub value: char,
}

impl ListExecInst {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for ListExecInst {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "LIST_EXEC_INST({})", self.value)
    }
}

impl AsFixMessageField for ListExecInst {
    const FIX_KEY: u32 = 69;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ListExecInst {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct AllocID {
    pub value: i32,
}

impl AllocID {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for AllocID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ALLOC_ID({})", self.value)
    }
}

impl AsFixMessageField for AllocID {
    const FIX_KEY: u32 = 70;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AllocID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocTransType {
    New,
    Replace,
    Cancel,
}

impl fmt::Display for AllocTransType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::New => "NEW",
                Self::Replace => "REPLACE",
                Self::Cancel => "CANCEL",
            }
        )
    }
}

impl AsFixMessageField for AllocTransType {
    const FIX_KEY: u32 = 71;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::New => "0",
                Self::Replace => "1",
                Self::Cancel => "2",
            }
        )
    }
}

impl FromFixMessageField for AllocTransType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::New),
            b"1" => Ok(Self::Replace),
            b"2" => Ok(Self::Cancel),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct RefAllocID {
    pub value: i32,
}

impl RefAllocID {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for RefAllocID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "REF_ALLOC_ID({})", self.value)
    }
}

impl AsFixMessageField for RefAllocID {
    const FIX_KEY: u32 = 72;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for RefAllocID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct NoOrders {
    pub value: i32,
}

impl NoOrders {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NoOrders {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NO_ORDERS({})", self.value)
    }
}

impl AsFixMessageField for NoOrders {
    const FIX_KEY: u32 = 73;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NoOrders {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct AvgPrxPrecision {
    pub value: i32,
}

impl AvgPrxPrecision {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for AvgPrxPrecision {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "AVG_PRX_PRECISION({})", self.value)
    }
}

impl AsFixMessageField for AvgPrxPrecision {
    const FIX_KEY: u32 = 74;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AvgPrxPrecision {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct TradeDate {
    pub value: String,
}

impl TradeDate {
    pub fn new(value: String) -> Self {
        Self { value }
    }
}

impl fmt::Display for TradeDate {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "TRADE_DATE({})", self.value)
    }
}

impl AsFixMessageField for TradeDate {
    const FIX_KEY: u32 = 75;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for TradeDate {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ExecBroker {
    pub value: char,
}

impl ExecBroker {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for ExecBroker {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "EXEC_BROKER({})", self.value)
    }
}

impl AsFixMessageField for ExecBroker {
    const FIX_KEY: u32 = 76;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ExecBroker {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OpenClose {
    pub value: char,
}

impl OpenClose {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for OpenClose {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "OPEN_CLOSE({})", self.value)
    }
}

impl AsFixMessageField for OpenClose {
    const FIX_KEY: u32 = 77;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OpenClose {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct NoAllocs {
    pub value: i32,
}

impl NoAllocs {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NoAllocs {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NO_ALLOCS({})", self.value)
    }
}

impl AsFixMessageField for NoAllocs {
    const FIX_KEY: u32 = 78;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NoAllocs {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct AllocAccount {
    pub value: char,
}

impl AllocAccount {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for AllocAccount {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ALLOC_ACCOUNT({})", self.value)
    }
}

impl AsFixMessageField for AllocAccount {
    const FIX_KEY: u32 = 79;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AllocAccount {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct AllocShares {
    pub value: i32,
}

impl AllocShares {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for AllocShares {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ALLOC_SHARES({})", self.value)
    }
}

impl AsFixMessageField for AllocShares {
    const FIX_KEY: u32 = 80;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for AllocShares {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum ProcessCode {
    Regular,
    SoftDollar,
    StepIn,
    StepOut,
    SoftDollarStepIn,
    SoftDollarStepOut,
    PlanSponsor,
}

impl fmt::Display for ProcessCode {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Regular => "REGULAR",
                Self::SoftDollar => "SOFT_DOLLAR",
                Self::StepIn => "STEP_IN",
                Self::StepOut => "STEP_OUT",
                Self::SoftDollarStepIn => "SOFT_DOLLAR_STEP_IN",
                Self::SoftDollarStepOut => "SOFT_DOLLAR_STEP_OUT",
                Self::PlanSponsor => "PLAN_SPONSOR",
            }
        )
    }
}

impl AsFixMessageField for ProcessCode {
    const FIX_KEY: u32 = 81;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Regular => "0",
                Self::SoftDollar => "1",
                Self::StepIn => "2",
                Self::StepOut => "3",
                Self::SoftDollarStepIn => "4",
                Self::SoftDollarStepOut => "5",
                Self::PlanSponsor => "6",
            }
        )
    }
}

impl FromFixMessageField for ProcessCode {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::Regular),
            b"1" => Ok(Self::SoftDollar),
            b"2" => Ok(Self::StepIn),
            b"3" => Ok(Self::StepOut),
            b"4" => Ok(Self::SoftDollarStepIn),
            b"5" => Ok(Self::SoftDollarStepOut),
            b"6" => Ok(Self::PlanSponsor),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct NoRpts {
    pub value: i32,
}

impl NoRpts {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NoRpts {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NO_RPTS({})", self.value)
    }
}

impl AsFixMessageField for NoRpts {
    const FIX_KEY: u32 = 82;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NoRpts {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct RptSeq {
    pub value: i32,
}

impl RptSeq {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for RptSeq {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "RPT_SEQ({})", self.value)
    }
}

impl AsFixMessageField for RptSeq {
    const FIX_KEY: u32 = 83;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for RptSeq {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct CxlQty {
    pub value: i32,
}

impl CxlQty {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for CxlQty {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "CXL_QTY({})", self.value)
    }
}

impl AsFixMessageField for CxlQty {
    const FIX_KEY: u32 = 84;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for CxlQty {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct NoDlvyInst {
    pub value: i32,
}

impl NoDlvyInst {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NoDlvyInst {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NO_DLVY_INST({})", self.value)
    }
}

impl AsFixMessageField for NoDlvyInst {
    const FIX_KEY: u32 = 85;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NoDlvyInst {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct DlvyInst {
    pub value: char,
}

impl DlvyInst {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for DlvyInst {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "DLVY_INST({})", self.value)
    }
}

impl AsFixMessageField for DlvyInst {
    const FIX_KEY: u32 = 86;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for DlvyInst {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocStatus {
    Accepted,
    Rejected,
    PartialAccept,
    Received,
}

impl fmt::Display for AllocStatus {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Accepted => "ACCEPTED",
                Self::Rejected => "REJECTED",
                Self::PartialAccept => "PARTIAL_ACCEPT",
                Self::Received => "RECEIVED",
            }
        )
    }
}

impl AsFixMessageField for AllocStatus {
    const FIX_KEY: u32 = 87;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Accepted => "0",
                Self::Rejected => "1",
                Self::PartialAccept => "2",
                Self::Received => "3",
            }
        )
    }
}

impl FromFixMessageField for AllocStatus {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::Accepted),
            b"1" => Ok(Self::Rejected),
            b"2" => Ok(Self::PartialAccept),
            b"3" => Ok(Self::Received),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocRejCode {
    UnknownAccount,
    IncorrectQuantity,
    IncorrectAveragePrice,
    UnknownExecutingBrokerMnemonic,
    CommissionDifference,
    UnknownOrderid,
    UnknownListid,
    Other,
}

impl fmt::Display for AllocRejCode {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::UnknownAccount => "UNKNOWN_ACCOUNT",
                Self::IncorrectQuantity => "INCORRECT_QUANTITY",
                Self::IncorrectAveragePrice => "INCORRECT_AVERAGE_PRICE",
                Self::UnknownExecutingBrokerMnemonic => "UNKNOWN_EXECUTING_BROKER_MNEMONIC",
                Self::CommissionDifference => "COMMISSION_DIFFERENCE",
                Self::UnknownOrderid => "UNKNOWN_ORDERID",
                Self::UnknownListid => "UNKNOWN_LISTID",
                Self::Other => "OTHER",
            }
        )
    }
}

impl AsFixMessageField for AllocRejCode {
    const FIX_KEY: u32 = 88;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::UnknownAccount => "0",
                Self::IncorrectQuantity => "1",
                Self::IncorrectAveragePrice => "2",
                Self::UnknownExecutingBrokerMnemonic => "3",
                Self::CommissionDifference => "4",
                Self::UnknownOrderid => "5",
                Self::UnknownListid => "6",
                Self::Other => "7",
            }
        )
    }
}

impl FromFixMessageField for AllocRejCode {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::UnknownAccount),
            b"1" => Ok(Self::IncorrectQuantity),
            b"2" => Ok(Self::IncorrectAveragePrice),
            b"3" => Ok(Self::UnknownExecutingBrokerMnemonic),
            b"4" => Ok(Self::CommissionDifference),
            b"5" => Ok(Self::UnknownOrderid),
            b"6" => Ok(Self::UnknownListid),
            b"7" => Ok(Self::Other),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct Signature {
    pub value: String,
}

impl Signature {
    pub fn new(value: String) -> Self {
        Self { value }
    }
}

impl fmt::Display for Signature {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SIGNATURE({})", self.value)
    }
}

impl AsFixMessageField for Signature {
    const FIX_KEY: u32 = 89;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Signature {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SecureDataLen {
    pub value: usize,
}

impl SecureDataLen {
    pub fn new(value: usize) -> Self {
        Self { value }
    }
}

impl fmt::Display for SecureDataLen {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SECURE_DATA_LEN({})", self.value)
    }
}

impl AsFixMessageField for SecureDataLen {
    const FIX_KEY: u32 = 90;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SecureDataLen {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SecureData {
    pub value: String,
}

impl SecureData {
    pub fn new(value: String) -> Self {
        Self { value }
    }
}

impl fmt::Display for SecureData {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SECURE_DATA({})", self.value)
    }
}

impl AsFixMessageField for SecureData {
    const FIX_KEY: u32 = 91;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SecureData {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct BrokerOfCredit {
    pub value: char,
}

impl BrokerOfCredit {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for BrokerOfCredit {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "BROKER_OF_CREDIT({})", self.value)
    }
}

impl AsFixMessageField for BrokerOfCredit {
    const FIX_KEY: u32 = 92;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for BrokerOfCredit {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SignatureLength {
    pub value: usize,
}

impl SignatureLength {
    pub fn new(value: usize) -> Self {
        Self { value }
    }
}

impl fmt::Display for SignatureLength {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SIGNATURE_LENGTH({})", self.value)
    }
}

impl AsFixMessageField for SignatureLength {
    const FIX_KEY: u32 = 93;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SignatureLength {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum EmailType {
    New,
    Reply,
    AdminReply,
}

impl fmt::Display for EmailType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::New => "NEW",
                Self::Reply => "REPLY",
                Self::AdminReply => "ADMIN_REPLY",
            }
        )
    }
}

impl AsFixMessageField for EmailType {
    const FIX_KEY: u32 = 94;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::New => "0",
                Self::Reply => "1",
                Self::AdminReply => "2",
            }
        )
    }
}

impl FromFixMessageField for EmailType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::New),
            b"1" => Ok(Self::Reply),
            b"2" => Ok(Self::AdminReply),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct RawDataLength {
    pub value: usize,
}

impl RawDataLength {
    pub fn new(value: usize) -> Self {
        Self { value }
    }
}

impl fmt::Display for RawDataLength {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "RAW_DATA_LENGTH({})", self.value)
    }
}

impl AsFixMessageField for RawDataLength {
    const FIX_KEY: u32 = 95;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for RawDataLength {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct RawData {
    pub value: String,
}

impl RawData {
    pub fn new(value: String) -> Self {
        Self { value }
    }
}

impl fmt::Display for RawData {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "RAW_DATA({})", self.value)
    }
}

impl AsFixMessageField for RawData {
    const FIX_KEY: u32 = 96;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for RawData {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct PossResend {
    pub value: char,
}

impl PossResend {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for PossResend {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "POSS_RESEND({})", self.value)
    }
}

impl AsFixMessageField for PossResend {
    const FIX_KEY: u32 = 97;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for PossResend {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum EncryptMethod {
    None,
    Pkcs,
    Des,
    PkcsDes,
    PgpDes,
    PgpDesMd5,
    PemDesMd5,
}

impl fmt::Display for EncryptMethod {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::None => "NONE",
                Self::Pkcs => "PKCS",
                Self::Des => "DES",
                Self::PkcsDes => "PKCS_DES",
                Self::PgpDes => "PGP_DES",
                Self::PgpDesMd5 => "PGP_DES_MD5",
                Self::PemDesMd5 => "PEM_DES_MD5",
            }
        )
    }
}

impl AsFixMessageField for EncryptMethod {
    const FIX_KEY: u32 = 98;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::None => "0",
                Self::Pkcs => "1",
                Self::Des => "2",
                Self::PkcsDes => "3",
                Self::PgpDes => "4",
                Self::PgpDesMd5 => "5",
                Self::PemDesMd5 => "6",
            }
        )
    }
}

impl FromFixMessageField for EncryptMethod {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::None),
            b"1" => Ok(Self::Pkcs),
            b"2" => Ok(Self::Des),
            b"3" => Ok(Self::PkcsDes),
            b"4" => Ok(Self::PgpDes),
            b"5" => Ok(Self::PgpDesMd5),
            b"6" => Ok(Self::PemDesMd5),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct StopPx {
    pub value: f64,
}

impl StopPx {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for StopPx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "STOP_PX({})", self.value)
    }
}

impl AsFixMessageField for StopPx {
    const FIX_KEY: u32 = 99;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for StopPx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum ExDestination {
    None,
    Posit,
}

impl fmt::Display for ExDestination {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::None => "NONE",
                Self::Posit => "POSIT",
            }
        )
    }
}

impl AsFixMessageField for ExDestination {
    const FIX_KEY: u32 = 100;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::None => "0",
                Self::Posit => "4",
            }
        )
    }
}

impl FromFixMessageField for ExDestination {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::None),
            b"4" => Ok(Self::Posit),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum CxlRejReason {
    TooLateToCancel,
    UnknownOrder,
}

impl fmt::Display for CxlRejReason {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::TooLateToCancel => "TOO_LATE_TO_CANCEL",
                Self::UnknownOrder => "UNKNOWN_ORDER",
            }
        )
    }
}

impl AsFixMessageField for CxlRejReason {
    const FIX_KEY: u32 = 102;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::TooLateToCancel => "0",
                Self::UnknownOrder => "1",
            }
        )
    }
}

impl FromFixMessageField for CxlRejReason {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::TooLateToCancel),
            b"1" => Ok(Self::UnknownOrder),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum OrdRejReason {
    BrokerOption,
    UnknownSymbol,
    ExchangeClosed,
    OrderExceedsLimit,
    TooLateToEnter,
}

impl fmt::Display for OrdRejReason {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::BrokerOption => "BROKER_OPTION",
                Self::UnknownSymbol => "UNKNOWN_SYMBOL",
                Self::ExchangeClosed => "EXCHANGE_CLOSED",
                Self::OrderExceedsLimit => "ORDER_EXCEEDS_LIMIT",
                Self::TooLateToEnter => "TOO_LATE_TO_ENTER",
            }
        )
    }
}

impl AsFixMessageField for OrdRejReason {
    const FIX_KEY: u32 = 103;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::BrokerOption => "0",
                Self::UnknownSymbol => "1",
                Self::ExchangeClosed => "2",
                Self::OrderExceedsLimit => "3",
                Self::TooLateToEnter => "4",
            }
        )
    }
}

impl FromFixMessageField for OrdRejReason {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"0" => Ok(Self::BrokerOption),
            b"1" => Ok(Self::UnknownSymbol),
            b"2" => Ok(Self::ExchangeClosed),
            b"3" => Ok(Self::OrderExceedsLimit),
            b"4" => Ok(Self::TooLateToEnter),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum IOIQualifier {
    AllOrNone,
    AtTheClose,
    InTouchWith,
    Limit,
    MoreBehind,
    AtTheOpen,
    TakingAPosition,
    CurrentQuote,
    PortfolioShowN,
    ThroughTheDay,
    Versus,
    Indication,
    CrossingOpportunity,
}

impl fmt::Display for IOIQualifier {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::AllOrNone => "ALL_OR_NONE",
                Self::AtTheClose => "AT_THE_CLOSE",
                Self::InTouchWith => "IN_TOUCH_WITH",
                Self::Limit => "LIMIT",
                Self::MoreBehind => "MORE_BEHIND",
                Self::AtTheOpen => "AT_THE_OPEN",
                Self::TakingAPosition => "TAKING_A_POSITION",
                Self::CurrentQuote => "CURRENT_QUOTE",
                Self::PortfolioShowN => "PORTFOLIO_SHOW_N",
                Self::ThroughTheDay => "THROUGH_THE_DAY",
                Self::Versus => "VERSUS",
                Self::Indication => "INDICATION",
                Self::CrossingOpportunity => "CROSSING_OPPORTUNITY",
            }
        )
    }
}

impl AsFixMessageField for IOIQualifier {
    const FIX_KEY: u32 = 104;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::AllOrNone => "A",
                Self::AtTheClose => "C",
                Self::InTouchWith => "I",
                Self::Limit => "L",
                Self::MoreBehind => "M",
                Self::AtTheOpen => "O",
                Self::TakingAPosition => "P",
                Self::CurrentQuote => "Q",
                Self::PortfolioShowN => "S",
                Self::ThroughTheDay => "T",
                Self::Versus => "V",
                Self::Indication => "W",
                Self::CrossingOpportunity => "X",
            }
        )
    }
}

impl FromFixMessageField for IOIQualifier {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"A" => Ok(Self::AllOrNone),
            b"C" => Ok(Self::AtTheClose),
            b"I" => Ok(Self::InTouchWith),
            b"L" => Ok(Self::Limit),
            b"M" => Ok(Self::MoreBehind),
            b"O" => Ok(Self::AtTheOpen),
            b"P" => Ok(Self::TakingAPosition),
            b"Q" => Ok(Self::CurrentQuote),
            b"S" => Ok(Self::PortfolioShowN),
            b"T" => Ok(Self::ThroughTheDay),
            b"V" => Ok(Self::Versus),
            b"W" => Ok(Self::Indication),
            b"X" => Ok(Self::CrossingOpportunity),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct WaveNo {
    pub value: char,
}

impl WaveNo {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for WaveNo {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "WAVE_NO({})", self.value)
    }
}

impl AsFixMessageField for WaveNo {
    const FIX_KEY: u32 = 105;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for WaveNo {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct Issuer {
    pub value: char,
}

impl Issuer {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for Issuer {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ISSUER({})", self.value)
    }
}

impl AsFixMessageField for Issuer {
    const FIX_KEY: u32 = 106;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for Issuer {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SecurityDesc {
    pub value: char,
}

impl SecurityDesc {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for SecurityDesc {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SECURITY_DESC({})", self.value)
    }
}

impl AsFixMessageField for SecurityDesc {
    const FIX_KEY: u32 = 107;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SecurityDesc {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct HeartBtInt {
    pub value: i32,
}

impl HeartBtInt {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for HeartBtInt {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "HEART_BT_INT({})", self.value)
    }
}

impl AsFixMessageField for HeartBtInt {
    const FIX_KEY: u32 = 108;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for HeartBtInt {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct ClientID {
    pub value: char,
}

impl ClientID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for ClientID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "CLIENT_ID({})", self.value)
    }
}

impl AsFixMessageField for ClientID {
    const FIX_KEY: u32 = 109;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ClientID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct MinQty {
    pub value: i32,
}

impl MinQty {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for MinQty {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "MIN_QTY({})", self.value)
    }
}

impl AsFixMessageField for MinQty {
    const FIX_KEY: u32 = 110;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for MinQty {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct MaxFloor {
    pub value: i32,
}

impl MaxFloor {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for MaxFloor {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "MAX_FLOOR({})", self.value)
    }
}

impl AsFixMessageField for MaxFloor {
    const FIX_KEY: u32 = 111;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for MaxFloor {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct TestReqID {
    pub value: char,
}

impl TestReqID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for TestReqID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "TEST_REQ_ID({})", self.value)
    }
}

impl AsFixMessageField for TestReqID {
    const FIX_KEY: u32 = 112;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for TestReqID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum ReportToExch {
    No,
    Yes,
}

impl fmt::Display for ReportToExch {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::No => "NO",
                Self::Yes => "YES",
            }
        )
    }
}

impl AsFixMessageField for ReportToExch {
    const FIX_KEY: u32 = 113;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::No => "N",
                Self::Yes => "Y",
            }
        )
    }
}

impl FromFixMessageField for ReportToExch {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"N" => Ok(Self::No),
            b"Y" => Ok(Self::Yes),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub enum LocateReqd {
    No,
    Yes,
}

impl fmt::Display for LocateReqd {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::No => "NO",
                Self::Yes => "YES",
            }
        )
    }
}

impl AsFixMessageField for LocateReqd {
    const FIX_KEY: u32 = 114;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::No => "N",
                Self::Yes => "Y",
            }
        )
    }
}

impl FromFixMessageField for LocateReqd {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"N" => Ok(Self::No),
            b"Y" => Ok(Self::Yes),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct OnBehalfOfCompID {
    pub value: char,
}

impl OnBehalfOfCompID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for OnBehalfOfCompID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ON_BEHALF_OF_COMP_ID({})", self.value)
    }
}

impl AsFixMessageField for OnBehalfOfCompID {
    const FIX_KEY: u32 = 115;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OnBehalfOfCompID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OnBehalfOfSubID {
    pub value: char,
}

impl OnBehalfOfSubID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for OnBehalfOfSubID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ON_BEHALF_OF_SUB_ID({})", self.value)
    }
}

impl AsFixMessageField for OnBehalfOfSubID {
    const FIX_KEY: u32 = 116;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OnBehalfOfSubID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct QuoteID {
    pub value: char,
}

impl QuoteID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for QuoteID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "QUOTE_ID({})", self.value)
    }
}

impl AsFixMessageField for QuoteID {
    const FIX_KEY: u32 = 117;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for QuoteID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct NetMoney {
    pub value: f64,
}

impl NetMoney {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for NetMoney {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NET_MONEY({})", self.value)
    }
}

impl AsFixMessageField for NetMoney {
    const FIX_KEY: u32 = 118;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NetMoney {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SettlCurrAmt {
    pub value: f64,
}

impl SettlCurrAmt {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for SettlCurrAmt {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SETTL_CURR_AMT({})", self.value)
    }
}

impl AsFixMessageField for SettlCurrAmt {
    const FIX_KEY: u32 = 119;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SettlCurrAmt {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct SettlCurrency {
    pub value: char,
}

impl SettlCurrency {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for SettlCurrency {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SETTL_CURRENCY({})", self.value)
    }
}

impl AsFixMessageField for SettlCurrency {
    const FIX_KEY: u32 = 120;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for SettlCurrency {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum ForexReq {
    No,
    Yes,
}

impl fmt::Display for ForexReq {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::No => "NO",
                Self::Yes => "YES",
            }
        )
    }
}

impl AsFixMessageField for ForexReq {
    const FIX_KEY: u32 = 121;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::No => "N",
                Self::Yes => "Y",
            }
        )
    }
}

impl FromFixMessageField for ForexReq {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"N" => Ok(Self::No),
            b"Y" => Ok(Self::Yes),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct OrigSendingTime {
    pub value: chrono::NaiveTime,
}

impl OrigSendingTime {
    pub fn new(value: chrono::NaiveTime) -> Self {
        Self { value }
    }
}

impl fmt::Display for OrigSendingTime {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "ORIG_SENDING_TIME({})", self.value)
    }
}

impl AsFixMessageField for OrigSendingTime {
    const FIX_KEY: u32 = 122;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OrigSendingTime {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum GapFillFlag {
    No,
    Yes,
}

impl fmt::Display for GapFillFlag {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::No => "NO",
                Self::Yes => "YES",
            }
        )
    }
}

impl AsFixMessageField for GapFillFlag {
    const FIX_KEY: u32 = 123;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::No => "N",
                Self::Yes => "Y",
            }
        )
    }
}

impl FromFixMessageField for GapFillFlag {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"N" => Ok(Self::No),
            b"Y" => Ok(Self::Yes),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct NoExecs {
    pub value: i32,
}

impl NoExecs {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NoExecs {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NO_EXECS({})", self.value)
    }
}

impl AsFixMessageField for NoExecs {
    const FIX_KEY: u32 = 124;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NoExecs {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum CxlType {
    FullRemainingQuantity,
    PartialCancel,
}

impl fmt::Display for CxlType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::FullRemainingQuantity => "FULL_REMAINING_QUANTITY",
                Self::PartialCancel => "PARTIAL_CANCEL",
            }
        )
    }
}

impl AsFixMessageField for CxlType {
    const FIX_KEY: u32 = 125;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::FullRemainingQuantity => "F",
                Self::PartialCancel => "P",
            }
        )
    }
}

impl FromFixMessageField for CxlType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"F" => Ok(Self::FullRemainingQuantity),
            b"P" => Ok(Self::PartialCancel),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct ExpireTime {
    pub value: chrono::NaiveTime,
}

impl ExpireTime {
    pub fn new(value: chrono::NaiveTime) -> Self {
        Self { value }
    }
}

impl fmt::Display for ExpireTime {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "EXPIRE_TIME({})", self.value)
    }
}

impl AsFixMessageField for ExpireTime {
    const FIX_KEY: u32 = 126;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for ExpireTime {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum DKReason {
    UnknownSymbol,
    WrongSide,
    QuantityExceedsOrder,
    NoMatchingOrder,
    PriceExceedsLimit,
    Other,
}

impl fmt::Display for DKReason {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::UnknownSymbol => "UNKNOWN_SYMBOL",
                Self::WrongSide => "WRONG_SIDE",
                Self::QuantityExceedsOrder => "QUANTITY_EXCEEDS_ORDER",
                Self::NoMatchingOrder => "NO_MATCHING_ORDER",
                Self::PriceExceedsLimit => "PRICE_EXCEEDS_LIMIT",
                Self::Other => "OTHER",
            }
        )
    }
}

impl AsFixMessageField for DKReason {
    const FIX_KEY: u32 = 127;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::UnknownSymbol => "A",
                Self::WrongSide => "B",
                Self::QuantityExceedsOrder => "C",
                Self::NoMatchingOrder => "D",
                Self::PriceExceedsLimit => "E",
                Self::Other => "Z",
            }
        )
    }
}

impl FromFixMessageField for DKReason {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"A" => Ok(Self::UnknownSymbol),
            b"B" => Ok(Self::WrongSide),
            b"C" => Ok(Self::QuantityExceedsOrder),
            b"D" => Ok(Self::NoMatchingOrder),
            b"E" => Ok(Self::PriceExceedsLimit),
            b"Z" => Ok(Self::Other),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct DeliverToCompID {
    pub value: char,
}

impl DeliverToCompID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for DeliverToCompID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "DELIVER_TO_COMP_ID({})", self.value)
    }
}

impl AsFixMessageField for DeliverToCompID {
    const FIX_KEY: u32 = 128;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for DeliverToCompID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct DeliverToSubID {
    pub value: char,
}

impl DeliverToSubID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for DeliverToSubID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "DELIVER_TO_SUB_ID({})", self.value)
    }
}

impl AsFixMessageField for DeliverToSubID {
    const FIX_KEY: u32 = 129;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for DeliverToSubID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum IOINaturalFlag {
    No,
    Yes,
}

impl fmt::Display for IOINaturalFlag {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::No => "NO",
                Self::Yes => "YES",
            }
        )
    }
}

impl AsFixMessageField for IOINaturalFlag {
    const FIX_KEY: u32 = 130;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::No => "N",
                Self::Yes => "Y",
            }
        )
    }
}

impl FromFixMessageField for IOINaturalFlag {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"N" => Ok(Self::No),
            b"Y" => Ok(Self::Yes),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct QuoteReqID {
    pub value: char,
}

impl QuoteReqID {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for QuoteReqID {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "QUOTE_REQ_ID({})", self.value)
    }
}

impl AsFixMessageField for QuoteReqID {
    const FIX_KEY: u32 = 131;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for QuoteReqID {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct BidPx {
    pub value: f64,
}

impl BidPx {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for BidPx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "BID_PX({})", self.value)
    }
}

impl AsFixMessageField for BidPx {
    const FIX_KEY: u32 = 132;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for BidPx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OfferPx {
    pub value: f64,
}

impl OfferPx {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for OfferPx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "OFFER_PX({})", self.value)
    }
}

impl AsFixMessageField for OfferPx {
    const FIX_KEY: u32 = 133;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OfferPx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct BidSize {
    pub value: i32,
}

impl BidSize {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for BidSize {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "BID_SIZE({})", self.value)
    }
}

impl AsFixMessageField for BidSize {
    const FIX_KEY: u32 = 134;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for BidSize {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct OfferSize {
    pub value: i32,
}

impl OfferSize {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for OfferSize {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "OFFER_SIZE({})", self.value)
    }
}

impl AsFixMessageField for OfferSize {
    const FIX_KEY: u32 = 135;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for OfferSize {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct NoMiscFees {
    pub value: i32,
}

impl NoMiscFees {
    pub fn new(value: i32) -> Self {
        Self { value }
    }
}

impl fmt::Display for NoMiscFees {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "NO_MISC_FEES({})", self.value)
    }
}

impl AsFixMessageField for NoMiscFees {
    const FIX_KEY: u32 = 136;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for NoMiscFees {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct MiscFeeAmt {
    pub value: f64,
}

impl MiscFeeAmt {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for MiscFeeAmt {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "MISC_FEE_AMT({})", self.value)
    }
}

impl AsFixMessageField for MiscFeeAmt {
    const FIX_KEY: u32 = 137;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for MiscFeeAmt {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub struct MiscFeeCurr {
    pub value: char,
}

impl MiscFeeCurr {
    pub fn new(value: char) -> Self {
        Self { value }
    }
}

impl fmt::Display for MiscFeeCurr {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "MISC_FEE_CURR({})", self.value)
    }
}

impl AsFixMessageField for MiscFeeCurr {
    const FIX_KEY: u32 = 138;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for MiscFeeCurr {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}

#[derive(Debug, PartialEq)]
pub enum MiscFeeType {
    Regulatory,
    Tax,
    LocalCommission,
    ExchangeFees,
    Stamp,
    Levy,
    Other,
}

impl fmt::Display for MiscFeeType {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f,
            "{}",
            match *self {
                Self::Regulatory => "REGULATORY",
                Self::Tax => "TAX",
                Self::LocalCommission => "LOCAL_COMMISSION",
                Self::ExchangeFees => "EXCHANGE_FEES",
                Self::Stamp => "STAMP",
                Self::Levy => "LEVY",
                Self::Other => "OTHER",
            }
        )
    }
}

impl AsFixMessageField for MiscFeeType {
    const FIX_KEY: u32 = 139;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(
            writer,
            "{}",
            match *self {
                Self::Regulatory => "1",
                Self::Tax => "2",
                Self::LocalCommission => "3",
                Self::ExchangeFees => "4",
                Self::Stamp => "5",
                Self::Levy => "6",
                Self::Other => "7",
            }
        )
    }
}

impl FromFixMessageField for MiscFeeType {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        match value {
            b"1" => Ok(Self::Regulatory),
            b"2" => Ok(Self::Tax),
            b"3" => Ok(Self::LocalCommission),
            b"4" => Ok(Self::ExchangeFees),
            b"5" => Ok(Self::Stamp),
            b"6" => Ok(Self::Levy),
            b"7" => Ok(Self::Other),
            _ => Err(FixParseError::InvalidData),
        }
    }
}

#[derive(Debug, PartialEq)]
pub struct PrevClosePx {
    pub value: f64,
}

impl PrevClosePx {
    pub fn new(value: f64) -> Self {
        Self { value }
    }
}

impl fmt::Display for PrevClosePx {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "PREV_CLOSE_PX({})", self.value)
    }
}

impl AsFixMessageField for PrevClosePx {
    const FIX_KEY: u32 = 140;

    fn encode_fix_value<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        write!(writer, "{}", self.value)
    }
}

impl FromFixMessageField for PrevClosePx {
    fn from_fix_value(value: &[u8]) -> Result<Self, FixParseError> {
        let value = std::str::from_utf8(value)?;
        let value = value.parse().map_err(|_e| FixParseError::InvalidData)?;
        Ok(Self { value })
    }
}
```

Message:
```rust
#[allow(unused_imports)]
use chrono::prelude::*;

#[allow(unused_imports)]
use super::fields::*;

#[allow(unused_imports)]
use std::{
    fmt,
    io::{self, Write},
};

#[allow(unused_imports)]
use crate::prelude::*;

#[derive(Debug, PartialEq)]
pub struct MessageHeader {
    pub msg_type: MsgType,
    pub sender_comp_id: SenderCompID,
    pub target_comp_id: TargetCompID,
    pub on_behalf_of_comp_id: Option<OnBehalfOfCompID>,
    pub deliver_to_comp_id: Option<DeliverToCompID>,
    pub secure_data_len: Option<SecureDataLen>,
    pub secure_data: Option<SecureData>,
    pub msg_seq_num: MsgSeqNum,
    pub sender_sub_id: Option<SenderSubID>,
    pub target_sub_id: Option<TargetSubID>,
    pub on_behalf_of_sub_id: Option<OnBehalfOfSubID>,
    pub deliver_to_sub_id: Option<DeliverToSubID>,
    pub poss_dup_flag: Option<PossDupFlag>,
    pub poss_resend: Option<PossResend>,
    pub sending_time: SendingTime,
    pub orig_sending_time: Option<OrigSendingTime>,
}

impl AsFixMessage for MessageHeader {
    #[allow(unused_variables)]
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.msg_type.encode_message(writer)?;
        self.sender_comp_id.encode_message(writer)?;
        self.target_comp_id.encode_message(writer)?;
        if let Some(v) = &self.on_behalf_of_comp_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.deliver_to_comp_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.secure_data_len {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.secure_data {
            v.encode_message(writer)?;
        }
        self.msg_seq_num.encode_message(writer)?;
        if let Some(v) = &self.sender_sub_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.target_sub_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.on_behalf_of_sub_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.deliver_to_sub_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.poss_dup_flag {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.poss_resend {
            v.encode_message(writer)?;
        }
        self.sending_time.encode_message(writer)?;
        if let Some(v) = &self.orig_sending_time {
            v.encode_message(writer)?;
        }

        Ok(())
    }
}

impl FromFixMessage for MessageHeader {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            msg_type: MsgType::decode_message(items)?,
            sender_comp_id: SenderCompID::decode_message(items)?,
            target_comp_id: TargetCompID::decode_message(items)?,
            on_behalf_of_comp_id: OnBehalfOfCompID::decode_message(items).ok(),
            deliver_to_comp_id: DeliverToCompID::decode_message(items).ok(),
            secure_data_len: SecureDataLen::decode_message(items).ok(),
            secure_data: SecureData::decode_message(items).ok(),
            msg_seq_num: MsgSeqNum::decode_message(items)?,
            sender_sub_id: SenderSubID::decode_message(items).ok(),
            target_sub_id: TargetSubID::decode_message(items).ok(),
            on_behalf_of_sub_id: OnBehalfOfSubID::decode_message(items).ok(),
            deliver_to_sub_id: DeliverToSubID::decode_message(items).ok(),
            poss_dup_flag: PossDupFlag::decode_message(items).ok(),
            poss_resend: PossResend::decode_message(items).ok(),
            sending_time: SendingTime::decode_message(items)?,
            orig_sending_time: OrigSendingTime::decode_message(items).ok(),
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageTrailer {
    pub signature_length: Option<SignatureLength>,
    pub signature: Option<Signature>,
}

impl AsFixMessage for MessageTrailer {
    #[allow(unused_variables)]
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        if let Some(v) = &self.signature_length {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.signature {
            v.encode_message(writer)?;
        }

        Ok(())
    }
}

impl FromFixMessage for MessageTrailer {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            signature_length: SignatureLength::decode_message(items).ok(),
            signature: Signature::decode_message(items).ok(),
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageHeartbeat {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub test_req_id: Option<TestReqID>,
}

impl MessageHeartbeat {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "0";
}

impl AsFixMessage for MessageHeartbeat {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.test_req_id {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageHeartbeat {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            test_req_id: TestReqID::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageTestRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub test_req_id: TestReqID,
}

impl MessageTestRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "1";
}

impl AsFixMessage for MessageTestRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.test_req_id.encode_message(writer)?;
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageTestRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            test_req_id: TestReqID::decode_message(items)?,
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageResendRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub begin_seq_no: BeginSeqNo,
    pub end_seq_no: EndSeqNo,
}

impl MessageResendRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "2";
}

impl AsFixMessage for MessageResendRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.begin_seq_no.encode_message(writer)?;
        self.end_seq_no.encode_message(writer)?;
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageResendRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            begin_seq_no: BeginSeqNo::decode_message(items)?,
            end_seq_no: EndSeqNo::decode_message(items)?,
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageReject {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub ref_seq_num: RefSeqNum,
    pub text: Option<Text>,
}

impl MessageReject {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "3";
}

impl AsFixMessage for MessageReject {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.ref_seq_num.encode_message(writer)?;
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageReject {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            ref_seq_num: RefSeqNum::decode_message(items)?,
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageSequenceReset {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub gap_fill_flag: Option<GapFillFlag>,
    pub new_seq_no: NewSeqNo,
}

impl MessageSequenceReset {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "4";
}

impl AsFixMessage for MessageSequenceReset {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.gap_fill_flag {
            v.encode_message(writer)?;
        }
        self.new_seq_no.encode_message(writer)?;
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageSequenceReset {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            gap_fill_flag: GapFillFlag::decode_message(items).ok(),
            new_seq_no: NewSeqNo::decode_message(items)?,
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageLogout {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub text: Option<Text>,
}

impl MessageLogout {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "5";
}

impl AsFixMessage for MessageLogout {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageLogout {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageIOI {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub io_iid: IOIid,
    pub ioi_trans_type: IOITransType,
    pub ioi_ref_id: Option<IOIRefID>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub side: Side,
    pub ioi_shares: IOIShares,
    pub price: Option<Price>,
    pub currency: Option<Currency>,
    pub valid_until_time: Option<ValidUntilTime>,
    pub ioi_qlty_ind: Option<IOIQltyInd>,
    pub ioi_oth_svc: Option<IOIOthSvc>,
    pub ioi_natural_flag: Option<IOINaturalFlag>,
    pub ioi_qualifier: Option<IOIQualifier>,
    pub text: Option<Text>,
}

impl MessageIOI {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "6";
}

impl AsFixMessage for MessageIOI {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.io_iid.encode_message(writer)?;
        self.ioi_trans_type.encode_message(writer)?;
        if let Some(v) = &self.ioi_ref_id {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        self.ioi_shares.encode_message(writer)?;
        if let Some(v) = &self.price {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.valid_until_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ioi_qlty_ind {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ioi_oth_svc {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ioi_natural_flag {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ioi_qualifier {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageIOI {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            io_iid: IOIid::decode_message(items)?,
            ioi_trans_type: IOITransType::decode_message(items)?,
            ioi_ref_id: IOIRefID::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            ioi_shares: IOIShares::decode_message(items)?,
            price: Price::decode_message(items).ok(),
            currency: Currency::decode_message(items).ok(),
            valid_until_time: ValidUntilTime::decode_message(items).ok(),
            ioi_qlty_ind: IOIQltyInd::decode_message(items).ok(),
            ioi_oth_svc: IOIOthSvc::decode_message(items).ok(),
            ioi_natural_flag: IOINaturalFlag::decode_message(items).ok(),
            ioi_qualifier: IOIQualifier::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageAdvertisement {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub adv_id: AdvId,
    pub adv_trans_type: AdvTransType,
    pub adv_ref_id: Option<AdvRefID>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub adv_side: AdvSide,
    pub shares: Shares,
    pub price: Option<Price>,
    pub currency: Option<Currency>,
    pub transact_time: Option<TransactTime>,
    pub text: Option<Text>,
}

impl MessageAdvertisement {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "7";
}

impl AsFixMessage for MessageAdvertisement {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.adv_id.encode_message(writer)?;
        self.adv_trans_type.encode_message(writer)?;
        if let Some(v) = &self.adv_ref_id {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.adv_side.encode_message(writer)?;
        self.shares.encode_message(writer)?;
        if let Some(v) = &self.price {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.transact_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageAdvertisement {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            adv_id: AdvId::decode_message(items)?,
            adv_trans_type: AdvTransType::decode_message(items)?,
            adv_ref_id: AdvRefID::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            adv_side: AdvSide::decode_message(items)?,
            shares: Shares::decode_message(items)?,
            price: Price::decode_message(items).ok(),
            currency: Currency::decode_message(items).ok(),
            transact_time: TransactTime::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub enum ExecutionReportNoMiscFees {
    MiscFeeAmt(MiscFeeAmt),
    MiscFeeCurr(MiscFeeCurr),
    MiscFeeType(MiscFeeType),
}

impl AsFixMessage for ExecutionReportNoMiscFees {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        match *self {
            Self::MiscFeeAmt(ref x) => x.encode_message(writer),
            Self::MiscFeeCurr(ref x) => x.encode_message(writer),
            Self::MiscFeeType(ref x) => x.encode_message(writer),
        }
    }
}

impl FromFixMessage for ExecutionReportNoMiscFees {
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        // This may be improved ...
        macro_rules! try_decode {
            ($t:tt) => {
                if let Ok(result) = $t::decode_message(items) {
                    return Ok(Self::$t(result));
                }
            };
        }

        try_decode!(MiscFeeAmt);
        try_decode!(MiscFeeCurr);
        try_decode!(MiscFeeType);

        Err(FixParseError::InvalidData)
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageExecutionReport {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub order_id: OrderID,
    pub cl_ord_id: Option<ClOrdID>,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub list_id: Option<ListID>,
    pub exec_id: ExecID,
    pub exec_trans_type: ExecTransType,
    pub exec_ref_id: Option<ExecRefID>,
    pub ord_status: OrdStatus,
    pub ord_rej_reason: Option<OrdRejReason>,
    pub account: Option<Account>,
    pub settlmnt_typ: Option<SettlmntTyp>,
    pub fut_sett_date: Option<FutSettDate>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub side: Side,
    pub order_qty: OrderQty,
    pub ord_type: Option<OrdType>,
    pub price: Option<Price>,
    pub stop_px: Option<StopPx>,
    pub currency: Option<Currency>,
    pub time_in_force: Option<TimeInForce>,
    pub expire_time: Option<ExpireTime>,
    pub exec_inst: Option<ExecInst>,
    pub rule_80_a: Option<Rule80A>,
    pub last_shares: LastShares,
    pub last_px: LastPx,
    pub last_mkt: Option<LastMkt>,
    pub last_capacity: Option<LastCapacity>,
    pub cum_qty: CumQty,
    pub avg_px: AvgPx,
    pub trade_date: Option<TradeDate>,
    pub transact_time: Option<TransactTime>,
    pub report_to_exch: Option<ReportToExch>,
    pub commission: Option<Commission>,
    pub comm_type: Option<CommType>,
    pub no_misc_fees: Option<ExecutionReportNoMiscFees>,
    pub net_money: Option<NetMoney>,
    pub settl_curr_amt: Option<SettlCurrAmt>,
    pub settl_currency: Option<SettlCurrency>,
    pub text: Option<Text>,
}

impl MessageExecutionReport {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "8";
}

impl AsFixMessage for MessageExecutionReport {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.order_id.encode_message(writer)?;
        if let Some(v) = &self.cl_ord_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.list_id {
            v.encode_message(writer)?;
        }
        self.exec_id.encode_message(writer)?;
        self.exec_trans_type.encode_message(writer)?;
        if let Some(v) = &self.exec_ref_id {
            v.encode_message(writer)?;
        }
        self.ord_status.encode_message(writer)?;
        if let Some(v) = &self.ord_rej_reason {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.account {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settlmnt_typ {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.fut_sett_date {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        self.order_qty.encode_message(writer)?;
        if let Some(v) = &self.ord_type {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.price {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.stop_px {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.time_in_force {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.expire_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_inst {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.rule_80_a {
            v.encode_message(writer)?;
        }
        self.last_shares.encode_message(writer)?;
        self.last_px.encode_message(writer)?;
        if let Some(v) = &self.last_mkt {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.last_capacity {
            v.encode_message(writer)?;
        }
        self.cum_qty.encode_message(writer)?;
        self.avg_px.encode_message(writer)?;
        if let Some(v) = &self.trade_date {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.transact_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.report_to_exch {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.commission {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.comm_type {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.no_misc_fees {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.net_money {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_curr_amt {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageExecutionReport {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            order_id: OrderID::decode_message(items)?,
            cl_ord_id: ClOrdID::decode_message(items).ok(),
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            list_id: ListID::decode_message(items).ok(),
            exec_id: ExecID::decode_message(items)?,
            exec_trans_type: ExecTransType::decode_message(items)?,
            exec_ref_id: ExecRefID::decode_message(items).ok(),
            ord_status: OrdStatus::decode_message(items)?,
            ord_rej_reason: OrdRejReason::decode_message(items).ok(),
            account: Account::decode_message(items).ok(),
            settlmnt_typ: SettlmntTyp::decode_message(items).ok(),
            fut_sett_date: FutSettDate::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            order_qty: OrderQty::decode_message(items)?,
            ord_type: OrdType::decode_message(items).ok(),
            price: Price::decode_message(items).ok(),
            stop_px: StopPx::decode_message(items).ok(),
            currency: Currency::decode_message(items).ok(),
            time_in_force: TimeInForce::decode_message(items).ok(),
            expire_time: ExpireTime::decode_message(items).ok(),
            exec_inst: ExecInst::decode_message(items).ok(),
            rule_80_a: Rule80A::decode_message(items).ok(),
            last_shares: LastShares::decode_message(items)?,
            last_px: LastPx::decode_message(items)?,
            last_mkt: LastMkt::decode_message(items).ok(),
            last_capacity: LastCapacity::decode_message(items).ok(),
            cum_qty: CumQty::decode_message(items)?,
            avg_px: AvgPx::decode_message(items)?,
            trade_date: TradeDate::decode_message(items).ok(),
            transact_time: TransactTime::decode_message(items).ok(),
            report_to_exch: ReportToExch::decode_message(items).ok(),
            commission: Commission::decode_message(items).ok(),
            comm_type: CommType::decode_message(items).ok(),
            no_misc_fees: ExecutionReportNoMiscFees::decode_message(items).ok(),
            net_money: NetMoney::decode_message(items).ok(),
            settl_curr_amt: SettlCurrAmt::decode_message(items).ok(),
            settl_currency: SettlCurrency::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageOrderCancelReject {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub order_id: OrderID,
    pub cl_ord_id: ClOrdID,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub list_id: Option<ListID>,
    pub cxl_rej_reason: Option<CxlRejReason>,
    pub text: Option<Text>,
}

impl MessageOrderCancelReject {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "9";
}

impl AsFixMessage for MessageOrderCancelReject {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.order_id.encode_message(writer)?;
        self.cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.list_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.cxl_rej_reason {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageOrderCancelReject {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            order_id: OrderID::decode_message(items)?,
            cl_ord_id: ClOrdID::decode_message(items)?,
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            list_id: ListID::decode_message(items).ok(),
            cxl_rej_reason: CxlRejReason::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageLogon {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub encrypt_method: EncryptMethod,
    pub heart_bt_int: HeartBtInt,
    pub raw_data_length: Option<RawDataLength>,
    pub raw_data: Option<RawData>,
}

impl MessageLogon {
    pub const MESSAGE_DEST: MessageDest = MessageDest::Admin;
    pub const MESSAGE_TYPE: &'static str = "A";
}

impl AsFixMessage for MessageLogon {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.encrypt_method.encode_message(writer)?;
        self.heart_bt_int.encode_message(writer)?;
        if let Some(v) = &self.raw_data_length {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.raw_data {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageLogon {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            encrypt_method: EncryptMethod::decode_message(items)?,
            heart_bt_int: HeartBtInt::decode_message(items)?,
            raw_data_length: RawDataLength::decode_message(items).ok(),
            raw_data: RawData::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageNews {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub orig_time: Option<OrigTime>,
    pub urgency: Option<Urgency>,
    pub relatd_sym: Option<RelatdSym>,
    pub lines_of_text: LinesOfText,
    pub text: Text,
    pub raw_data_length: Option<RawDataLength>,
    pub raw_data: Option<RawData>,
}

impl MessageNews {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "B";
}

impl AsFixMessage for MessageNews {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.orig_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.urgency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.relatd_sym {
            v.encode_message(writer)?;
        }
        self.lines_of_text.encode_message(writer)?;
        self.text.encode_message(writer)?;
        if let Some(v) = &self.raw_data_length {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.raw_data {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageNews {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            orig_time: OrigTime::decode_message(items).ok(),
            urgency: Urgency::decode_message(items).ok(),
            relatd_sym: RelatdSym::decode_message(items).ok(),
            lines_of_text: LinesOfText::decode_message(items)?,
            text: Text::decode_message(items)?,
            raw_data_length: RawDataLength::decode_message(items).ok(),
            raw_data: RawData::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageEmail {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub email_type: EmailType,
    pub orig_time: Option<OrigTime>,
    pub relatd_sym: Option<RelatdSym>,
    pub order_id: Option<OrderID>,
    pub cl_ord_id: Option<ClOrdID>,
    pub lines_of_text: LinesOfText,
    pub text: Text,
    pub raw_data_length: Option<RawDataLength>,
    pub raw_data: Option<RawData>,
}

impl MessageEmail {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "C";
}

impl AsFixMessage for MessageEmail {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.email_type.encode_message(writer)?;
        if let Some(v) = &self.orig_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.relatd_sym {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.order_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.cl_ord_id {
            v.encode_message(writer)?;
        }
        self.lines_of_text.encode_message(writer)?;
        self.text.encode_message(writer)?;
        if let Some(v) = &self.raw_data_length {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.raw_data {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageEmail {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            email_type: EmailType::decode_message(items)?,
            orig_time: OrigTime::decode_message(items).ok(),
            relatd_sym: RelatdSym::decode_message(items).ok(),
            order_id: OrderID::decode_message(items).ok(),
            cl_ord_id: ClOrdID::decode_message(items).ok(),
            lines_of_text: LinesOfText::decode_message(items)?,
            text: Text::decode_message(items)?,
            raw_data_length: RawDataLength::decode_message(items).ok(),
            raw_data: RawData::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageNewOrderSingle {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub cl_ord_id: ClOrdID,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub account: Option<Account>,
    pub settlmnt_typ: Option<SettlmntTyp>,
    pub fut_sett_date: Option<FutSettDate>,
    pub handl_inst: HandlInst,
    pub exec_inst: Option<ExecInst>,
    pub min_qty: Option<MinQty>,
    pub max_floor: Option<MaxFloor>,
    pub ex_destination: Option<ExDestination>,
    pub process_code: Option<ProcessCode>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub prev_close_px: Option<PrevClosePx>,
    pub side: Side,
    pub locate_reqd: Option<LocateReqd>,
    pub order_qty: OrderQty,
    pub ord_type: OrdType,
    pub price: Option<Price>,
    pub stop_px: Option<StopPx>,
    pub currency: Option<Currency>,
    pub io_iid: Option<IOIid>,
    pub quote_id: Option<QuoteID>,
    pub time_in_force: Option<TimeInForce>,
    pub expire_time: Option<ExpireTime>,
    pub commission: Option<Commission>,
    pub comm_type: Option<CommType>,
    pub rule_80_a: Option<Rule80A>,
    pub forex_req: Option<ForexReq>,
    pub settl_currency: Option<SettlCurrency>,
    pub text: Option<Text>,
}

impl MessageNewOrderSingle {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "D";
}

impl AsFixMessage for MessageNewOrderSingle {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.account {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settlmnt_typ {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.fut_sett_date {
            v.encode_message(writer)?;
        }
        self.handl_inst.encode_message(writer)?;
        if let Some(v) = &self.exec_inst {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.min_qty {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.max_floor {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ex_destination {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.process_code {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.prev_close_px {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        if let Some(v) = &self.locate_reqd {
            v.encode_message(writer)?;
        }
        self.order_qty.encode_message(writer)?;
        self.ord_type.encode_message(writer)?;
        if let Some(v) = &self.price {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.stop_px {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.io_iid {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.quote_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.time_in_force {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.expire_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.commission {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.comm_type {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.rule_80_a {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.forex_req {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageNewOrderSingle {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            cl_ord_id: ClOrdID::decode_message(items)?,
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            account: Account::decode_message(items).ok(),
            settlmnt_typ: SettlmntTyp::decode_message(items).ok(),
            fut_sett_date: FutSettDate::decode_message(items).ok(),
            handl_inst: HandlInst::decode_message(items)?,
            exec_inst: ExecInst::decode_message(items).ok(),
            min_qty: MinQty::decode_message(items).ok(),
            max_floor: MaxFloor::decode_message(items).ok(),
            ex_destination: ExDestination::decode_message(items).ok(),
            process_code: ProcessCode::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            prev_close_px: PrevClosePx::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            locate_reqd: LocateReqd::decode_message(items).ok(),
            order_qty: OrderQty::decode_message(items)?,
            ord_type: OrdType::decode_message(items)?,
            price: Price::decode_message(items).ok(),
            stop_px: StopPx::decode_message(items).ok(),
            currency: Currency::decode_message(items).ok(),
            io_iid: IOIid::decode_message(items).ok(),
            quote_id: QuoteID::decode_message(items).ok(),
            time_in_force: TimeInForce::decode_message(items).ok(),
            expire_time: ExpireTime::decode_message(items).ok(),
            commission: Commission::decode_message(items).ok(),
            comm_type: CommType::decode_message(items).ok(),
            rule_80_a: Rule80A::decode_message(items).ok(),
            forex_req: ForexReq::decode_message(items).ok(),
            settl_currency: SettlCurrency::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageNewOrderList {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub list_id: ListID,
    pub wave_no: Option<WaveNo>,
    pub list_seq_no: ListSeqNo,
    pub list_no_ords: ListNoOrds,
    pub list_exec_inst: Option<ListExecInst>,
    pub cl_ord_id: ClOrdID,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub account: Option<Account>,
    pub settlmnt_typ: Option<SettlmntTyp>,
    pub fut_sett_date: Option<FutSettDate>,
    pub handl_inst: HandlInst,
    pub exec_inst: Option<ExecInst>,
    pub min_qty: Option<MinQty>,
    pub max_floor: Option<MaxFloor>,
    pub ex_destination: Option<ExDestination>,
    pub process_code: Option<ProcessCode>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub prev_close_px: Option<PrevClosePx>,
    pub side: Side,
    pub locate_reqd: Option<LocateReqd>,
    pub order_qty: OrderQty,
    pub ord_type: OrdType,
    pub price: Option<Price>,
    pub stop_px: Option<StopPx>,
    pub currency: Option<Currency>,
    pub time_in_force: Option<TimeInForce>,
    pub expire_time: Option<ExpireTime>,
    pub commission: Option<Commission>,
    pub comm_type: Option<CommType>,
    pub rule_80_a: Option<Rule80A>,
    pub forex_req: Option<ForexReq>,
    pub settl_currency: Option<SettlCurrency>,
    pub text: Option<Text>,
}

impl MessageNewOrderList {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "E";
}

impl AsFixMessage for MessageNewOrderList {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.list_id.encode_message(writer)?;
        if let Some(v) = &self.wave_no {
            v.encode_message(writer)?;
        }
        self.list_seq_no.encode_message(writer)?;
        self.list_no_ords.encode_message(writer)?;
        if let Some(v) = &self.list_exec_inst {
            v.encode_message(writer)?;
        }
        self.cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.account {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settlmnt_typ {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.fut_sett_date {
            v.encode_message(writer)?;
        }
        self.handl_inst.encode_message(writer)?;
        if let Some(v) = &self.exec_inst {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.min_qty {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.max_floor {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ex_destination {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.process_code {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.prev_close_px {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        if let Some(v) = &self.locate_reqd {
            v.encode_message(writer)?;
        }
        self.order_qty.encode_message(writer)?;
        self.ord_type.encode_message(writer)?;
        if let Some(v) = &self.price {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.stop_px {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.time_in_force {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.expire_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.commission {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.comm_type {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.rule_80_a {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.forex_req {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageNewOrderList {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            list_id: ListID::decode_message(items)?,
            wave_no: WaveNo::decode_message(items).ok(),
            list_seq_no: ListSeqNo::decode_message(items)?,
            list_no_ords: ListNoOrds::decode_message(items)?,
            list_exec_inst: ListExecInst::decode_message(items).ok(),
            cl_ord_id: ClOrdID::decode_message(items)?,
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            account: Account::decode_message(items).ok(),
            settlmnt_typ: SettlmntTyp::decode_message(items).ok(),
            fut_sett_date: FutSettDate::decode_message(items).ok(),
            handl_inst: HandlInst::decode_message(items)?,
            exec_inst: ExecInst::decode_message(items).ok(),
            min_qty: MinQty::decode_message(items).ok(),
            max_floor: MaxFloor::decode_message(items).ok(),
            ex_destination: ExDestination::decode_message(items).ok(),
            process_code: ProcessCode::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            prev_close_px: PrevClosePx::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            locate_reqd: LocateReqd::decode_message(items).ok(),
            order_qty: OrderQty::decode_message(items)?,
            ord_type: OrdType::decode_message(items)?,
            price: Price::decode_message(items).ok(),
            stop_px: StopPx::decode_message(items).ok(),
            currency: Currency::decode_message(items).ok(),
            time_in_force: TimeInForce::decode_message(items).ok(),
            expire_time: ExpireTime::decode_message(items).ok(),
            commission: Commission::decode_message(items).ok(),
            comm_type: CommType::decode_message(items).ok(),
            rule_80_a: Rule80A::decode_message(items).ok(),
            forex_req: ForexReq::decode_message(items).ok(),
            settl_currency: SettlCurrency::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageOrderCancelRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub orig_cl_ord_id: OrigClOrdID,
    pub order_id: Option<OrderID>,
    pub cl_ord_id: ClOrdID,
    pub list_id: Option<ListID>,
    pub cxl_type: CxlType,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub side: Side,
    pub order_qty: OrderQty,
    pub text: Option<Text>,
}

impl MessageOrderCancelRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "F";
}

impl AsFixMessage for MessageOrderCancelRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.orig_cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.order_id {
            v.encode_message(writer)?;
        }
        self.cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.list_id {
            v.encode_message(writer)?;
        }
        self.cxl_type.encode_message(writer)?;
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        self.order_qty.encode_message(writer)?;
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageOrderCancelRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            orig_cl_ord_id: OrigClOrdID::decode_message(items)?,
            order_id: OrderID::decode_message(items).ok(),
            cl_ord_id: ClOrdID::decode_message(items)?,
            list_id: ListID::decode_message(items).ok(),
            cxl_type: CxlType::decode_message(items)?,
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            order_qty: OrderQty::decode_message(items)?,
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageOrderCancelReplaceRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub order_id: Option<OrderID>,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub orig_cl_ord_id: OrigClOrdID,
    pub cl_ord_id: ClOrdID,
    pub list_id: Option<ListID>,
    pub account: Option<Account>,
    pub settlmnt_typ: Option<SettlmntTyp>,
    pub fut_sett_date: Option<FutSettDate>,
    pub handl_inst: HandlInst,
    pub exec_inst: Option<ExecInst>,
    pub min_qty: Option<MinQty>,
    pub max_floor: Option<MaxFloor>,
    pub ex_destination: Option<ExDestination>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub side: Side,
    pub order_qty: OrderQty,
    pub ord_type: OrdType,
    pub price: Option<Price>,
    pub stop_px: Option<StopPx>,
    pub currency: Option<Currency>,
    pub time_in_force: Option<TimeInForce>,
    pub expire_time: Option<ExpireTime>,
    pub commission: Option<Commission>,
    pub comm_type: Option<CommType>,
    pub rule_80_a: Option<Rule80A>,
    pub forex_req: Option<ForexReq>,
    pub settl_currency: Option<SettlCurrency>,
    pub text: Option<Text>,
}

impl MessageOrderCancelReplaceRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "G";
}

impl AsFixMessage for MessageOrderCancelReplaceRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.order_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        self.orig_cl_ord_id.encode_message(writer)?;
        self.cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.list_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.account {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settlmnt_typ {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.fut_sett_date {
            v.encode_message(writer)?;
        }
        self.handl_inst.encode_message(writer)?;
        if let Some(v) = &self.exec_inst {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.min_qty {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.max_floor {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.ex_destination {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        self.order_qty.encode_message(writer)?;
        self.ord_type.encode_message(writer)?;
        if let Some(v) = &self.price {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.stop_px {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.time_in_force {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.expire_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.commission {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.comm_type {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.rule_80_a {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.forex_req {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageOrderCancelReplaceRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            order_id: OrderID::decode_message(items).ok(),
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            orig_cl_ord_id: OrigClOrdID::decode_message(items)?,
            cl_ord_id: ClOrdID::decode_message(items)?,
            list_id: ListID::decode_message(items).ok(),
            account: Account::decode_message(items).ok(),
            settlmnt_typ: SettlmntTyp::decode_message(items).ok(),
            fut_sett_date: FutSettDate::decode_message(items).ok(),
            handl_inst: HandlInst::decode_message(items)?,
            exec_inst: ExecInst::decode_message(items).ok(),
            min_qty: MinQty::decode_message(items).ok(),
            max_floor: MaxFloor::decode_message(items).ok(),
            ex_destination: ExDestination::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            order_qty: OrderQty::decode_message(items)?,
            ord_type: OrdType::decode_message(items)?,
            price: Price::decode_message(items).ok(),
            stop_px: StopPx::decode_message(items).ok(),
            currency: Currency::decode_message(items).ok(),
            time_in_force: TimeInForce::decode_message(items).ok(),
            expire_time: ExpireTime::decode_message(items).ok(),
            commission: Commission::decode_message(items).ok(),
            comm_type: CommType::decode_message(items).ok(),
            rule_80_a: Rule80A::decode_message(items).ok(),
            forex_req: ForexReq::decode_message(items).ok(),
            settl_currency: SettlCurrency::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageOrderStatusRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub order_id: Option<OrderID>,
    pub cl_ord_id: ClOrdID,
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub side: Side,
}

impl MessageOrderStatusRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "H";
}

impl AsFixMessage for MessageOrderStatusRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.order_id {
            v.encode_message(writer)?;
        }
        self.cl_ord_id.encode_message(writer)?;
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageOrderStatusRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            order_id: OrderID::decode_message(items).ok(),
            cl_ord_id: ClOrdID::decode_message(items)?,
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocationNoOrders {
    ClOrdID(ClOrdID),
    OrderID(OrderID),
    ListID(ListID),
    WaveNo(WaveNo),
}

impl AsFixMessage for AllocationNoOrders {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        match *self {
            Self::ClOrdID(ref x) => x.encode_message(writer),
            Self::OrderID(ref x) => x.encode_message(writer),
            Self::ListID(ref x) => x.encode_message(writer),
            Self::WaveNo(ref x) => x.encode_message(writer),
        }
    }
}

impl FromFixMessage for AllocationNoOrders {
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        // This may be improved ...
        macro_rules! try_decode {
            ($t:tt) => {
                if let Ok(result) = $t::decode_message(items) {
                    return Ok(Self::$t(result));
                }
            };
        }

        try_decode!(ClOrdID);
        try_decode!(OrderID);
        try_decode!(ListID);
        try_decode!(WaveNo);

        Err(FixParseError::InvalidData)
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocationNoExecs {
    ExecID(ExecID),
    LastShares(LastShares),
    LastPx(LastPx),
    LastMkt(LastMkt),
}

impl AsFixMessage for AllocationNoExecs {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        match *self {
            Self::ExecID(ref x) => x.encode_message(writer),
            Self::LastShares(ref x) => x.encode_message(writer),
            Self::LastPx(ref x) => x.encode_message(writer),
            Self::LastMkt(ref x) => x.encode_message(writer),
        }
    }
}

impl FromFixMessage for AllocationNoExecs {
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        // This may be improved ...
        macro_rules! try_decode {
            ($t:tt) => {
                if let Ok(result) = $t::decode_message(items) {
                    return Ok(Self::$t(result));
                }
            };
        }

        try_decode!(ExecID);
        try_decode!(LastShares);
        try_decode!(LastPx);
        try_decode!(LastMkt);

        Err(FixParseError::InvalidData)
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocationNoMiscFees {
    MiscFeeAmt(MiscFeeAmt),
    MiscFeeCurr(MiscFeeCurr),
    MiscFeeType(MiscFeeType),
}

impl AsFixMessage for AllocationNoMiscFees {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        match *self {
            Self::MiscFeeAmt(ref x) => x.encode_message(writer),
            Self::MiscFeeCurr(ref x) => x.encode_message(writer),
            Self::MiscFeeType(ref x) => x.encode_message(writer),
        }
    }
}

impl FromFixMessage for AllocationNoMiscFees {
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        // This may be improved ...
        macro_rules! try_decode {
            ($t:tt) => {
                if let Ok(result) = $t::decode_message(items) {
                    return Ok(Self::$t(result));
                }
            };
        }

        try_decode!(MiscFeeAmt);
        try_decode!(MiscFeeCurr);
        try_decode!(MiscFeeType);

        Err(FixParseError::InvalidData)
    }
}

#[derive(Debug, PartialEq)]
pub enum AllocationNoAllocs {
    AllocAccount(AllocAccount),
    AllocShares(AllocShares),
    ProcessCode(ProcessCode),
    ExecBroker(ExecBroker),
    ClientID(ClientID),
    Commission(Commission),
    CommType(CommType),
    NoDlvyInst(NoDlvyInst),
    BrokerOfCredit(BrokerOfCredit),
    DlvyInst(DlvyInst),
}

impl AsFixMessage for AllocationNoAllocs {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        match *self {
            Self::AllocAccount(ref x) => x.encode_message(writer),
            Self::AllocShares(ref x) => x.encode_message(writer),
            Self::ProcessCode(ref x) => x.encode_message(writer),
            Self::ExecBroker(ref x) => x.encode_message(writer),
            Self::ClientID(ref x) => x.encode_message(writer),
            Self::Commission(ref x) => x.encode_message(writer),
            Self::CommType(ref x) => x.encode_message(writer),
            Self::NoDlvyInst(ref x) => x.encode_message(writer),
            Self::BrokerOfCredit(ref x) => x.encode_message(writer),
            Self::DlvyInst(ref x) => x.encode_message(writer),
        }
    }
}

impl FromFixMessage for AllocationNoAllocs {
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        // This may be improved ...
        macro_rules! try_decode {
            ($t:tt) => {
                if let Ok(result) = $t::decode_message(items) {
                    return Ok(Self::$t(result));
                }
            };
        }

        try_decode!(AllocAccount);
        try_decode!(AllocShares);
        try_decode!(ProcessCode);
        try_decode!(ExecBroker);
        try_decode!(ClientID);
        try_decode!(Commission);
        try_decode!(CommType);
        try_decode!(NoDlvyInst);
        try_decode!(BrokerOfCredit);
        try_decode!(DlvyInst);

        Err(FixParseError::InvalidData)
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageAllocation {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub alloc_id: AllocID,
    pub alloc_trans_type: AllocTransType,
    pub ref_alloc_id: Option<RefAllocID>,
    pub no_orders: AllocationNoOrders,
    pub no_execs: Option<AllocationNoExecs>,
    pub side: Side,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub shares: Shares,
    pub avg_px: AvgPx,
    pub currency: Option<Currency>,
    pub avg_prx_precision: Option<AvgPrxPrecision>,
    pub trade_date: TradeDate,
    pub transact_time: Option<TransactTime>,
    pub settlmnt_typ: Option<SettlmntTyp>,
    pub fut_sett_date: Option<FutSettDate>,
    pub net_money: Option<NetMoney>,
    pub no_misc_fees: Option<AllocationNoMiscFees>,
    pub settl_curr_amt: Option<SettlCurrAmt>,
    pub settl_currency: Option<SettlCurrency>,
    pub open_close: Option<OpenClose>,
    pub text: Option<Text>,
    pub no_allocs: AllocationNoAllocs,
}

impl MessageAllocation {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "J";
}

impl AsFixMessage for MessageAllocation {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.alloc_id.encode_message(writer)?;
        self.alloc_trans_type.encode_message(writer)?;
        if let Some(v) = &self.ref_alloc_id {
            v.encode_message(writer)?;
        }
        self.no_orders.encode_message(writer)?;
        if let Some(v) = &self.no_execs {
            v.encode_message(writer)?;
        }
        self.side.encode_message(writer)?;
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.shares.encode_message(writer)?;
        self.avg_px.encode_message(writer)?;
        if let Some(v) = &self.currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.avg_prx_precision {
            v.encode_message(writer)?;
        }
        self.trade_date.encode_message(writer)?;
        if let Some(v) = &self.transact_time {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settlmnt_typ {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.fut_sett_date {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.net_money {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.no_misc_fees {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_curr_amt {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.settl_currency {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.open_close {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.no_allocs.encode_message(writer)?;
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageAllocation {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            alloc_id: AllocID::decode_message(items)?,
            alloc_trans_type: AllocTransType::decode_message(items)?,
            ref_alloc_id: RefAllocID::decode_message(items).ok(),
            no_orders: AllocationNoOrders::decode_message(items)?,
            no_execs: AllocationNoExecs::decode_message(items).ok(),
            side: Side::decode_message(items)?,
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            shares: Shares::decode_message(items)?,
            avg_px: AvgPx::decode_message(items)?,
            currency: Currency::decode_message(items).ok(),
            avg_prx_precision: AvgPrxPrecision::decode_message(items).ok(),
            trade_date: TradeDate::decode_message(items)?,
            transact_time: TransactTime::decode_message(items).ok(),
            settlmnt_typ: SettlmntTyp::decode_message(items).ok(),
            fut_sett_date: FutSettDate::decode_message(items).ok(),
            net_money: NetMoney::decode_message(items).ok(),
            no_misc_fees: AllocationNoMiscFees::decode_message(items).ok(),
            settl_curr_amt: SettlCurrAmt::decode_message(items).ok(),
            settl_currency: SettlCurrency::decode_message(items).ok(),
            open_close: OpenClose::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            no_allocs: AllocationNoAllocs::decode_message(items)?,
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageListCancelRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub list_id: ListID,
    pub wave_no: Option<WaveNo>,
    pub text: Option<Text>,
}

impl MessageListCancelRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "K";
}

impl AsFixMessage for MessageListCancelRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.list_id.encode_message(writer)?;
        if let Some(v) = &self.wave_no {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageListCancelRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            list_id: ListID::decode_message(items)?,
            wave_no: WaveNo::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageListExecute {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub list_id: ListID,
    pub wave_no: Option<WaveNo>,
    pub text: Option<Text>,
}

impl MessageListExecute {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "L";
}

impl AsFixMessage for MessageListExecute {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.list_id.encode_message(writer)?;
        if let Some(v) = &self.wave_no {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageListExecute {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            list_id: ListID::decode_message(items)?,
            wave_no: WaveNo::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageListStatusRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub list_id: ListID,
    pub wave_no: Option<WaveNo>,
    pub text: Option<Text>,
}

impl MessageListStatusRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "M";
}

impl AsFixMessage for MessageListStatusRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.list_id.encode_message(writer)?;
        if let Some(v) = &self.wave_no {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageListStatusRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            list_id: ListID::decode_message(items)?,
            wave_no: WaveNo::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub enum ListStatusNoOrders {
    ClOrdID(ClOrdID),
    CumQty(CumQty),
    CxlQty(CxlQty),
    AvgPx(AvgPx),
}

impl AsFixMessage for ListStatusNoOrders {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        match *self {
            Self::ClOrdID(ref x) => x.encode_message(writer),
            Self::CumQty(ref x) => x.encode_message(writer),
            Self::CxlQty(ref x) => x.encode_message(writer),
            Self::AvgPx(ref x) => x.encode_message(writer),
        }
    }
}

impl FromFixMessage for ListStatusNoOrders {
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        // This may be improved ...
        macro_rules! try_decode {
            ($t:tt) => {
                if let Ok(result) = $t::decode_message(items) {
                    return Ok(Self::$t(result));
                }
            };
        }

        try_decode!(ClOrdID);
        try_decode!(CumQty);
        try_decode!(CxlQty);
        try_decode!(AvgPx);

        Err(FixParseError::InvalidData)
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageListStatus {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub list_id: ListID,
    pub wave_no: Option<WaveNo>,
    pub no_rpts: NoRpts,
    pub rpt_seq: RptSeq,
    pub no_orders: ListStatusNoOrders,
}

impl MessageListStatus {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "N";
}

impl AsFixMessage for MessageListStatus {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.list_id.encode_message(writer)?;
        if let Some(v) = &self.wave_no {
            v.encode_message(writer)?;
        }
        self.no_rpts.encode_message(writer)?;
        self.rpt_seq.encode_message(writer)?;
        self.no_orders.encode_message(writer)?;
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageListStatus {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            list_id: ListID::decode_message(items)?,
            wave_no: WaveNo::decode_message(items).ok(),
            no_rpts: NoRpts::decode_message(items)?,
            rpt_seq: RptSeq::decode_message(items)?,
            no_orders: ListStatusNoOrders::decode_message(items)?,
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageAllocationInstructionAck {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub client_id: Option<ClientID>,
    pub exec_broker: Option<ExecBroker>,
    pub alloc_id: AllocID,
    pub trade_date: TradeDate,
    pub transact_time: Option<TransactTime>,
    pub alloc_status: AllocStatus,
    pub alloc_rej_code: Option<AllocRejCode>,
    pub text: Option<Text>,
}

impl MessageAllocationInstructionAck {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "P";
}

impl AsFixMessage for MessageAllocationInstructionAck {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.client_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_broker {
            v.encode_message(writer)?;
        }
        self.alloc_id.encode_message(writer)?;
        self.trade_date.encode_message(writer)?;
        if let Some(v) = &self.transact_time {
            v.encode_message(writer)?;
        }
        self.alloc_status.encode_message(writer)?;
        if let Some(v) = &self.alloc_rej_code {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageAllocationInstructionAck {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            client_id: ClientID::decode_message(items).ok(),
            exec_broker: ExecBroker::decode_message(items).ok(),
            alloc_id: AllocID::decode_message(items)?,
            trade_date: TradeDate::decode_message(items)?,
            transact_time: TransactTime::decode_message(items).ok(),
            alloc_status: AllocStatus::decode_message(items)?,
            alloc_rej_code: AllocRejCode::decode_message(items).ok(),
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageDontKnowTrade {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub order_id: Option<OrderID>,
    pub exec_id: Option<ExecID>,
    pub dk_reason: DKReason,
    pub symbol: Symbol,
    pub side: Side,
    pub order_qty: OrderQty,
    pub last_shares: LastShares,
    pub last_px: LastPx,
    pub text: Option<Text>,
}

impl MessageDontKnowTrade {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "Q";
}

impl AsFixMessage for MessageDontKnowTrade {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.order_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.exec_id {
            v.encode_message(writer)?;
        }
        self.dk_reason.encode_message(writer)?;
        self.symbol.encode_message(writer)?;
        self.side.encode_message(writer)?;
        self.order_qty.encode_message(writer)?;
        self.last_shares.encode_message(writer)?;
        self.last_px.encode_message(writer)?;
        if let Some(v) = &self.text {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageDontKnowTrade {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            order_id: OrderID::decode_message(items).ok(),
            exec_id: ExecID::decode_message(items).ok(),
            dk_reason: DKReason::decode_message(items)?,
            symbol: Symbol::decode_message(items)?,
            side: Side::decode_message(items)?,
            order_qty: OrderQty::decode_message(items)?,
            last_shares: LastShares::decode_message(items)?,
            last_px: LastPx::decode_message(items)?,
            text: Text::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageQuoteRequest {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub quote_req_id: QuoteReqID,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub prev_close_px: Option<PrevClosePx>,
    pub side: Option<Side>,
    pub order_qty: Option<OrderQty>,
}

impl MessageQuoteRequest {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "R";
}

impl AsFixMessage for MessageQuoteRequest {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        self.quote_req_id.encode_message(writer)?;
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.prev_close_px {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.side {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.order_qty {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageQuoteRequest {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            quote_req_id: QuoteReqID::decode_message(items)?,
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            prev_close_px: PrevClosePx::decode_message(items).ok(),
            side: Side::decode_message(items).ok(),
            order_qty: OrderQty::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}

#[derive(Debug, PartialEq)]
pub struct MessageQuote {
    // Common fields
    pub header: MessageHeader,
    pub trailer: MessageTrailer,

    // Custom fields
    pub quote_req_id: Option<QuoteReqID>,
    pub quote_id: QuoteID,
    pub symbol: Symbol,
    pub symbol_sfx: Option<SymbolSfx>,
    pub security_id: Option<SecurityID>,
    pub id_source: Option<IDSource>,
    pub issuer: Option<Issuer>,
    pub security_desc: Option<SecurityDesc>,
    pub bid_px: BidPx,
    pub offer_px: Option<OfferPx>,
    pub bid_size: Option<BidSize>,
    pub offer_size: Option<OfferSize>,
    pub valid_until_time: Option<ValidUntilTime>,
}

impl MessageQuote {
    pub const MESSAGE_DEST: MessageDest = MessageDest::App;
    pub const MESSAGE_TYPE: &'static str = "S";
}

impl AsFixMessage for MessageQuote {
    fn encode_message<W>(&self, writer: &mut W) -> io::Result<()>
    where
        W: Write,
    {
        self.header.encode_message(writer)?;
        if let Some(v) = &self.quote_req_id {
            v.encode_message(writer)?;
        }
        self.quote_id.encode_message(writer)?;
        self.symbol.encode_message(writer)?;
        if let Some(v) = &self.symbol_sfx {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_id {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.id_source {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.issuer {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.security_desc {
            v.encode_message(writer)?;
        }
        self.bid_px.encode_message(writer)?;
        if let Some(v) = &self.offer_px {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.bid_size {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.offer_size {
            v.encode_message(writer)?;
        }
        if let Some(v) = &self.valid_until_time {
            v.encode_message(writer)?;
        }
        self.trailer.encode_message(writer)?;

        Ok(())
    }
}

impl FromFixMessage for MessageQuote {
    #[allow(unused_variables)]
    fn decode_message(items: &FixFieldItems) -> Result<Self, FixParseError> {
        Ok(Self {
            header: MessageHeader::decode_message(items)?,
            quote_req_id: QuoteReqID::decode_message(items).ok(),
            quote_id: QuoteID::decode_message(items)?,
            symbol: Symbol::decode_message(items)?,
            symbol_sfx: SymbolSfx::decode_message(items).ok(),
            security_id: SecurityID::decode_message(items).ok(),
            id_source: IDSource::decode_message(items).ok(),
            issuer: Issuer::decode_message(items).ok(),
            security_desc: SecurityDesc::decode_message(items).ok(),
            bid_px: BidPx::decode_message(items)?,
            offer_px: OfferPx::decode_message(items).ok(),
            bid_size: BidSize::decode_message(items).ok(),
            offer_size: OfferSize::decode_message(items).ok(),
            valid_until_time: ValidUntilTime::decode_message(items).ok(),
            trailer: MessageTrailer::decode_message(items)?,
        })
    }
}
```