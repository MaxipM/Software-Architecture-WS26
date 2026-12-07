# GOSPL Domain Model & Glossary (Task 4)

## Domain Model

![Conceptual UML Class Diagram of Domain Model](./domain-model.png)

## Glossary
| Concept | Definition |
|---|---|
| **Company** | The issuer that convenes shareholder meetings and issues share classes. |
| **BoardOfDirectors** | The governing body of the company. It calls the AGM and puts resolutions on the agenda. |
| **ShareClass** | A category of shares (e.g. A, B, preferred) with its own number of votes per share and associated rights. |
| **ShareRegistry** | The authoritative record of who owns how many shares of which class. It is the source of truth for the record-date snapshot. |
| **Holding** | The ownership record for a quantity of shares of one class held by a shareholder as of a given date. |
| **Party** | A verified person or legal entity that participates in the system (abstract). |
| **Shareholder** | A party that owns shares and holds voting rights (abstract). It is either individual or institutional. |
| **IndividualShareholder** | A natural person who owns shares. |
| **InstitutionalShareholder** | A legal entity (e.g. fund, bank, pension fund) that owns shares. |
| **Representative** | A party authorised to act on a shareholder's behalf through a proxy. |
| **LegalCounsel** | A lawyer, law firm or the law department of the company advising the company and checking resolutions for legal compliance. |
| **AnnualGeneralMeeting** | The AGM, with a date, a record date, a status, an agenda and deadlines. |
| **AGMAdministrators** | A company staff member or service provider who organises the meeting: setting up the agenda, deadlines and participant access. |
| **Resolution** | An agenda item put to a vote, with its type, required majority and whether it can be vetoed. |
| **Deadline** | A cut-off time for voting, proxy changes or veto filing. |
| **VotingEntitlement** | The number of votes a shareholder may cast at a meeting, derived from holdings and share-class weights at the record date. |
| **Proxy** | A revocable delegation of a shareholder's voting rights to a representative for a meeting, with a scope and validity period. |
| **Ballot** | A shareholder's collection of voting instructions for one meeting. |
| **VoteInstruction** | A versioned choice (For, Against or Abstain) on one resolution, cast by the shareholder or by a proxy holder. |
| **VoteScrutineer** | Designated individuals who verify the validity of votes and proxies, counts them and certifies the result of a resolution. |
| **VetoRight** | A right carried by a share class that allows blocking certain resolutions. |
| **Veto** | The exercise of a veto right against one resolution. |
| **ResolutionOutcome** | The weighted tally and final result of a resolution, including whether it was blocked by a veto. |
| **AuditEntry** | A single immutable, hash-chained log record of a vote, proxy or veto event. |
| **AuditTrail** | The complete, ordered and tamper-evident collection of audit entries for a meeting, used as evidence for legal compliance. |
	
	
	
	
	
	
	
	
	
	
	
	
	