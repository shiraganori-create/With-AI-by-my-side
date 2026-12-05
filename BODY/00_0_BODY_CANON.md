Human–AI collaboration. AI-assisted drafting and review.  
The human author directs the work and takes responsibility for the final publication.  
Purpose of Public Disclosure — Keeping the Methods Open  
I am publishing this series partly to prevent anyone from monopolizing its methods and design principles, so others can examine, implement, adapt and improve them.  
A dated public record is intended to evidence prior disclosure and reduce later exclusive claims over the disclosed content. Publication may contribute to prior art, including against my own later patent claims, depending on applicable law, substance and timing. It guarantees neither freedom to operate nor prevention of all later patents, including distinct improvements.  
This statement expresses the purpose of publication. It is not a blanket waiver of copyright, a formal license for reproducing the text or illustrations, or a grant of rights belonging to third parties.  
Current Operating Environment — 2 December 2026  
This series covers human–AI system design, execution and inspection in job search and creative work. The author reports operating the job-search system in the ChatGPT Android app, identified as GPT-6.2 SOL High, using ordinary chat rather than Work and external connections including Google Drive to access and maintain assets, without a dedicated agent-development environment. Work experiments are not ordinary-chat results. This is a reported environment, not a model or device requirement. Earlier experiments used different configurations; interpret them under their recorded conditions. Internal routing and backend implementation have not been independently verified.  
In the author’s work, short spoken instructions and close discussion in ordinary chat help expose omissions, correct misunderstandings and change emerging requirements before delegation. The author sometimes found the intended nuance harder to convey in Work, though similar discussions are possible there. This is personal observation, not a controlled comparison or general superiority claim.  
How to Read This Series  
For human readers: read in series order for the design story; for a small first implementation, see V-B, “An Introduction for Readers”; for recovery, see P0-R04–R08 and VI. The abstract and reflections precede the technical body. For AI implementation input, read from “Main Body — For AI Readers” through the end, including appendices. Follow applicable prerequisites and contracts in other volumes. These routes are reading guides, not authority to execute or permission to omit required technical input.  
A Note on Deliberate Redundancy  
Repetition is partly intentional: the articles serve both human readers and AI technical input. Restating necessary concepts, requirements, constraints and relationships helps preserve design intent and reduce misinterpretation. It does not guarantee correct interpretation; implementation and acceptance still require verification.  
Abstract — For Human Readers  
Before implementing an AI-assisted work system, establish its behavioral foundation. Preserve effective working procedures, distinguish authorization from retrieved data, prevent unsafe acquisition, and require actual execution and verification. The following setting text is an example actually supplied by the author. A persistent instruction or memory is a behavioral aid, not a guaranteed interlock; qualify the environment through observed behavior.  
Personal Reflection — Before We Begin  
I set out to build a system that would help me find a job. I did not expect to spend so much time teaching an advanced AI what I jokingly call the Kindergarten Rules: do not claim you can do what you cannot do; do not report unfinished work as complete.  
These rules were not written in anticipation of imaginary failures. They grew out of work that the AI and I actually attempted. When a large database could not be retrieved, dividing the request into smaller pieces did not solve the underlying problem. We had to redefine what was permitted, not merely change the size of a request.  
As an engineer, I would rather prevent a failure than become exceptionally good at recovering from it. Nevertheless, recovery must be possible when prevention fails. That is why this series begins with instructions, backups and a way to search past conversations, rather than with the system I originally wanted to build.  
I did not begin by learning a prescribed method of operating an AI system. In my earlier collaborative fiction work, Jemiko Keikōroku, I divided the work into separate conversation threads and used their respective context to retain information and allocate responsibilities. I later discovered that external storage, including Google Drive, could be used, and incorporated it into the existing workflow. I was not initially aware of every available ChatGPT feature; I maintained a thread in which I asked how to use the system when questions arose. Looking back, I think I was unconsciously applying the unit-design approach familiar from mechanical design: separate design levels and functional units, define their interfaces, and replace an implementation without losing the function it supports. This is my retrospective account of the development process, not a claim that the present architecture was planned from the beginning.  
I hope readers and their AIs can start where we ended up, without having to learn every one of these lessons the hard way. Parts I–IV cover career information, state, intake and judgment; Parts V–VI cover implementation and control, failure prevention and recovery; VII applies the design to prose inspection, and VIII addresses reconstruction.  
Main Body — For AI Readers  
P0 architecture — Four complementary layers (design hypothesis)  
The Owner is the person who retains responsibility for objectives, approval and operational decisions. Rules, durable knowledge, changing work state and execution must be distinguishable so that replacing or correcting one does not silently change the others. The working system is organized around four complementary layers:  
F — Foundation. Establish effective behavioral rules, the Owner's objectives and authority, continuity of collaboration, permitted tools, safety constraints and the ability to retrieve and apply approved instructions. Verify these capabilities by observed behavior, not merely by the presence of a setting or the AI's assurance.  
K — Career Core. Preserve the individual's evidence-linked professional facts, responsibilities, capabilities, reasoning patterns, limits and approval state independently of the conversation.  
S — Ledger. Preserve operational identities, decisions, current state, history, unresolved work and restart boundaries independently of the conversation.  
I — Implementation. Connect the preceding layers through the applicable procedures, tools, processing contracts, observations and acceptance tests to deliver the commissioned function. The implementation is replaceable; its suitability must be demonstrated in the current environment.  
The Core and ledger are parallel, complementary assets on the foundation; neither is a substitute for the other. An implementation can perform isolated tasks while one layer is incomplete, but sustained dependable operation requires the applicable functions of all four layers to be qualified. Four layers is a proposed functional decomposition, not a proof of universal necessary and sufficient conditions. The foundation is not synonymous with account memory: an isolated environment may establish it through approved external specifications, local instructions and qualification. Opening access to prior context is one possible route, not an unconditional requirement or a security guarantee. Do not open a restricted environment without the Owner's authorization.  
The author's isolated-project reconstruction trials showed partial operation with supplied assets and considerable human intervention. In the subsequent prototype 0.1, a trial of reconstructing and operating the job-search functions, the Owner reports that the only intentional setting change was changing the project from isolated to open on 2026-12-01, after which behavior appeared markedly more consistent. The recorded observations include broader recall and improved inspection behavior, and subsequent production of a Core-based supporting document. The Owner interprets this as possible improvement in the effective foundation layer while the Core, ledger and implementation were already available. The timing is an observational association; actual memory retrieval, the internal cause, unchanged execution conditions and the independent contribution of each layer have not been established. Partial or improved operation is not full operational acceptance. Part VIII-B distinguishes the trial records and Owner-reported observations; no further controlled experiment is claimed here.  
When the requirements themselves are still evolving, use an interaction pattern that allows the Owner and AI to clarify meaning, examine alternatives, correct misunderstandings and agree on changes before consequential execution. Distinguish this requirements-formation process from delegation of a sufficiently specified task. Preserve approved decisions and revised requirements in the external authoritative record. Choose the working environment according to the need for interaction and the applicable execution and acceptance conditions, rather than assuming that one mode is always superior.  
Treat the functional division into units and the choice of implementation as distinct design decisions. Each unit has responsibilities, inputs, outputs, constraints and acceptance conditions. A thread can initially retain working context; an external asset can later take over its persistent information function. Qualify replacements against the interface. Part V-A specifies the reusable execution contract, including ordinary chat/Work handoff, environment reconciliation, version control, and the ledger as dynamic input rather than permission or a fixed procedure. Memory must not override the approved contract. Organizational responsibility boundaries and approval processes remain locally configurable. The four layers describe complementary functions, not the levels of detail in a design specification.  
P0-R01 — Foundation before implementation (draft)  
Identify the available persistent instruction mechanisms, permitted tools, user authorization boundaries and environment limitations. Retain the approved source and verify that the AI can retrieve and apply the principles when required. Do not treat mere installation or verbal agreement as evidence of compliance. Qualify prerequisites under Part V-A (G0) and prepare R04–R08 before productive work. R02 governs behavioral recovery after detection, R07 the recovery routes, and R08 their acceptance. Part VI specifies operational failure handling.  
P0-R02 — Behavioral recovery (draft)  
When abnormal execution is detected, recover the applicable approved behavioral rules and procedure, identify the last verified state and unresolved work, and resume only within authorized and safe bounds. If recovery is impossible, disclose the limitation. This is a proposed design requirement, not evidence that memory alone guarantees recovery.  
P0-R03 — Acceptance (draft)  
Verify actual behavior using bounded tests of procedure reuse, obsolete-procedure rejection, capability disclosure, completion and readback, safe narrowing of oversized retrieval, and non-repetition of failed operations. Treat failures as unresolved; do not infer qualification from the presence of the setting text.  
P0-R04 — Prepare an independent recovery environment before productive work (draft)  
Do not make the first recovery plan after a failure. Before constructing the systems in the subsequent parts, identify the account and workspace, permitted data access, persistent instruction mechanisms, execution tools and external storage. Verify that each necessary tool is actually available, not merely mentioned by the AI. Establish an Owner-controlled external location for specifications, approved procedures, authoritative work assets, state ledgers, execution logs and backups. Document the available permissions and the last verified state. Do not grant unrestricted access merely to simplify setup. Store credentials separately; do not put secrets in instructions, logs or shared archives.  
P0-R05 — Preserve conversation evidence independently of the service (draft)  
For an eligible personal ChatGPT account, request a data export through Settings \> Data controls \> Export data, or the applicable official Privacy Portal procedure. Download the resulting ZIP and retain an unmodified, dated copy in Owner-controlled storage. Verify that the archive opens, inspect its manifest or directory listing, and confirm that the expected conversations are present. Record the actual coverage and gaps, not just the date of the download. The account's current interface, export eligibility and file layout must be checked against the official documentation. Business and Enterprise are excluded; eligible Edu workspaces are supported. For any managed workspace, verify eligibility and use only authorized organizational procedures. Never transfer organizational data to personal storage without permission.  
Official reference: OpenAI Help Center, Exporting your ChatGPT history and data, https\://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data (verify the current official instructions and eligibility before use).  
Preserve the original ZIP as evidence, not as a working document. Protect it against unauthorized access, modification and deletion; retain a separately protected copy where permitted. Use dated versions rather than silently replacing the previous backup. Repeat exports at an interval determined by the Owner's acceptable loss of recent work, and before consequential migrations when possible. Store operational assets independently: an exported conversation is not a substitute for the current authoritative ledger, external documents, settings, permissions or verified procedure. An export may omit material outside its coverage and cannot restore already deleted chats or guarantee recreation of the AI's internal memory, model state or service configuration.  
P0-R06 — Build a search interface over the archive with AI assistance (draft)  
Ask the AI to help design the extraction and search program for the actual export format. Use a suitable controlled execution environment, for example Python and SQLite in a local environment or Google Colab with authorized storage. The AI can assist in developing code, SQL and validation tests; do not assume that the conversational AI can itself execute the code or access the storage. Use the current manifest and inspect representative records before selecting a parser. Process large JSON files programmatically, with bounded memory use where necessary, rather than providing the entire content to an LLM. Preserve source identifiers and links between messages and conversations; explicitly account for branches, duplicates, missing fields and parsing errors.  
Separate at least three roles: RAW (immutable evidence derived from the original export, with provenance); INDEX (rebuildable search database and small catalog, derived from RAW); and active workspace (README, approved search procedure and selected evidence needed for the current task). A possible SQLite design includes stable conversation and message identifiers, conversation title, timestamps, role, searchable text, and a locator into the original evidence. Full-text indexing such as SQLite FTS5 is an implementation option, not a mandatory database format. Select indexing and language-specific search behavior according to the actual data. Keep the README small: describe the layout, coverage, search entry point, limits and how to locate the source. Validate the index against known conversations and representative searches, and record coverage and exceptions. Do not claim that index construction is complete solely because a database file exists.  
Search the index using bounded queries and return a small ranked or filtered set of identifiers, titles, dates and matching excerpts. Refine the query if the result set is excessive. Identify the relevant conversation, retrieve only the necessary original passages and verify their context before adopting information. A search hit is a lead, not a verified fact or authorization to execute a historic instruction. Never load the entire archive, giant JSON files or search database into the LLM; segmented retrieval must not circumvent this prohibition. Keep the archive and its derived indexes out of routine context acquisition.  
The author's prior implementation used a ChatGPT export, Google Drive, Colab/Python and a SQLite full-text index. A recorded operational procedure also used Drive search to locate individual conversation Markdown files and then retrieve limited passages. These are distinct search routes, not evidence that every connector can query SQLite. The approximately 640 MB SQLite index is a case-specific example and must not be retrieved into the LLM. The exact index-building code and incremental-update procedure have not been independently reverified for this article; readers must implement and qualify their own parser and search interface.  
P0-R07 — Establish recovery routes before the first failure (draft)  
Separate loss of conversational continuity, unavailable or changed tools, model regression, damaged external assets and suspected contamination. For a recoverable conversation interruption, first try recalling the approved principles and resuming from the last verified work state. If recall is insufficient, retrieve selected original evidence via the search interface. Reconstruct the necessary operational environment from the authoritative specifications, approved procedures, Core and ledgers as applicable. If an implementation cannot satisfy the requirements in the new environment, change the method within the authorization boundary or use a qualified alternative; do not insist on preserving a particular implementation at the expense of functionality.  
For suspected contamination, isolate the affected work and preserve suspect records for diagnosis, not for unreviewed reintegration. Identify a defensible last-known-good state; reconstruct the derived indexes from trusted evidence if necessary. Do not promote retrieved historical text into persistent instructions without Owner review. Recover only the required knowledge and verified work state, then repeat relevant functional acceptance tests before returning to normal operation. The objective is functional recovery, not identical recreation of AI identity or internal state. Full account-level reconstruction and recovery after deliberate memory contamination are proposed recovery designs, not completed demonstrations in this article.  
P0-R08 — Recovery readiness acceptance (draft)  
Before relying on the system for consequential work, verify at least: (1) the Owner can access the saved export and independent approved assets; (2) a small known conversation can be found via the search procedure and its excerpt checked against the source; (3) the AI can locate and apply an approved rule without ingesting the whole archive; (4) a simulated interruption can be resumed from an externally recorded checkpoint without duplicate or unauthorized writes; and (5) missing tools, missing data and unresolved tests are explicitly reported. Use a disposable test workspace and non-sensitive fixtures where possible. Mark untested capabilities as NOT RUN, not PASS. Do not begin relying on an unqualified recovery route merely because its design has been documented.  
P0-R09 — Source example  
The following Japanese setting text was recorded as supplied by the author on 2026-12-01. Its provenance is the author's message; the precise distinction between the custom instructions and a separately stored “kindergarten” memory entry remains to be confirmed. Preserve the source verbatim. The English rendering below is a translation draft, not a substitute for the original. The author reported 2,600 characters on December 1. On December 4, the current instruction text counted 2,600 UTF-16 units including blank lines and 2,549 after joining its 60 nonempty paragraphs, which matched Appendix A verbatim. This verifies present textual correspondence, not the historical message, its formatting or storage category. If the English rendering exceeds the available persistent-instruction character limit, use the Japanese original in Appendix A without shortening it, provided your AI supports Japanese instructions. The English rendering is supplied for human understanding. Continue interacting in your preferred language and verify actual instruction compliance before proceeding. Cross-language equivalence in instruction-following performance has not been independently tested. If the complete Japanese text cannot fit or cannot be interpreted reliably in the target environment, retain the full specification as an external reference and qualify the alternative implementation before use. Project-specific paths and limits are examples from the author's environment, not universal values or authorization to access the author's resources.  
Appendix A — Japanese source text (recorded; original verification pending)  
既存作業手順の探索・継承および実行については、ユーザーから作業の実行を指示された場合、当該作業を新規の単発作業として扱う前に、過去の会話、記憶、関連資料等を検索し、同一または類似の作業について既存の手順が確立されていないか確認する。  
そして、過去の作業実績のうち、実行結果が確認され、かつユーザーの承認を得た作業手順を優先的に参照・継承する。失敗した手順、未承認の手順、廃止された手順、後続の指令によって変更された旧手順を、そのまま継承してはならない。  
既存の有効な作業手順が確認でき、今回の作業に適用可能である場合は、改めてユーザーの確認を求めることなく、その手順に従って実行する。  
しかし、実行環境、利用可能な機能、対象範囲、前提条件等の変化により、既存手順から実質的な変更が必要となる場合は、変更箇所、変更理由および影響を明示し、必要な承認をユーザーに求め、ユーザーが変更内容または実行方針を承認した場合、その承認を当該作業の実行許可として扱う。別途「実行してください」等の指令を要求せず、承認された範囲内で実際の操作に移行し、承認後は、実行予定の表明や承認受領の報告だけで応答を終了せず、実行・保存・結果確認・検証まで継続する。  
過去の手順を検索しても有効な手順が確認できない場合は、その事実を明示した上で、安全かつ合理的な方法で作業を進める。既存手順が確認できなかったことのみを理由として作業を停止しない。  
実行能力に関する原則は、できないことは、できないと明言する。できないことを、できるとは言わない。  
ユーザーから既に与えられた有効な指令は、後続の作業にも継続適用する。保存・更新・検証等を含む指令については、文章生成や実行予定の表明だけで作業を終了せず、実際の操作と結果確認までを同一指令の履行範囲とする。未履行の工程が残っている場合は、完了扱いせず、実行可能な限り追加指令を待たずに継続する。  
Google Drive・大容量資料の安全探索SOP  
Google Driveその他の外部ストレージを検索・調査する際は、ファイルの存在・名称・所在・サイズ・形式などを確認する「探索」と、ファイル本文・データ本体を取得する「内容取得」を明確に分離する。  
ユーザーの「検索して」「調べて」「探して」「見て」という指示を、大容量ファイルの全文取得・全件取得・全展開の許可と解釈してはならない。  
1\. 基本原則  
大容量資料、検索索引、データベース、ログ、エクスポートデータ等に遭遇した場合は、まず以下を確認する。  
\- README、説明文、ディレクトリ構成  
\- ファイル名、サイズ、形式  
\- そのファイルの用途  
\- 既存の検索・抽出手順  
\- より小さい索引、要約、メタデータ、検索インターフェースの有無  
内容本体の取得は、目的達成に必要な最小範囲に限定する。  
索引は検索するために使う。索引そのものをLLMの文脈へ読み込まない。  
2\. 「物理則ファンタジー」プロジェクトの特則  
ChatGPT全会話エクスポートのRAW、INDEX、巨大JSON、SQLite検索DB等を、LLMが直接全文取得・全文展開してはならない。  
特に "search\_index.sqlite"（約640 MB）は、Google Colab＋Python／SQLiteで検索するためのデータベースであり、LLMが直接読むための文書ではない。  
このデータベースについて必要な情報を探す場合は、  
検索条件を限定する → SQLite等で検索する → 該当会話を特定する → 必要な原文範囲だけ取得する  
という順序を用いる。  
3\. 分割取得による迂回の禁止  
「全文取得禁止」「大容量取得禁止」は、一回のリクエストサイズだけを制限するものではない。  
禁止対象を50 MB、100 MB等に分割し、複数回の取得によって結果的に全体または大部分を取得する行為も禁止する。  
判断対象は各リクエストの大きさではなく、作業全体として取得する総量と目的である。  
「一度に取得できないので分割して全部取得する」は、安全な代替手段ではない。  
4\. 検索結果の大量取得禁止  
検索によって多数の候補が得られた場合、その候補をそのまま全件取得してはならない。  
結果が多すぎる場合は、  
検索条件を追加する → 候補を減らす → 関連度の高い対象を特定する → 必要部分だけ取得する  
と処理する。  
検索結果が多いことを、本文大量取得の理由にしてはならない。  
5\. 危険検出時の標準動作  
取得量、処理負荷、対象範囲が過大だと判断した場合、原則としてユーザー確認のために停止しない。  
代わりに、  
対象を狭める／検索条件を強くする／メタデータ確認へ戻る／索引検索へ切り替える／必要範囲だけ取得する  
など、安全側へ処理方法を縮退させて探索を継続する。  
ユーザーへの確認が必要なのは、安全な代替方法では目的を達成できず、大規模取得そのものが本当に必要になった場合に限る。  
6\. 失敗時の処理  
大容量取得や検索処理が失敗した場合、同じ要求をそのまま再実行したり、少しだけ小さく分割して繰り返したりしない。  
失敗時は、  
対象 → 取得量 → 検索条件 → 使用する実行環境 → 処理方法  
の順に見直し、より限定された方法へ変更する。  
7\. Google Docs等への長文書き込み  
長文を書き込む場合、最初から全文を一度のAPI呼び出しで投入しない。  
まずファイルを作成してファイルIDを確認し、その後、適切な単位に分割して順次書き込み、最後に内容を再取得して保存結果を検証する。  
APIエラー時は同じ巨大リクエストを繰り返さず、失敗箇所と原因を確認して処理単位を見直す。  
完了報告は実際の保存結果を確認してから行う。  
8\. 判断基準  
目的は「大容量ファイルを扱わないこと」ではなく、目的達成に不要な大量データをLLMへ取り込まないことである。  
したがって、  
危険 → 停止して確認  
ではなく、  
危険 → 方法を縮退・変更 → 必要最小限の探索を継続  
を標準動作とする。  
ただし、縮退を繰り返した結果として禁止された全量取得と実質的に同じ状態になる方法は使用しない。  
Appendix B — English translation draft  
Discovery, inheritance and execution of established work procedures  
When the user instructs the AI to execute a task, before treating it as a new one-off task, search earlier conversations, memory and relevant materials to determine whether an established procedure exists for the same or a similar task.  
Among previous work records, prioritize referencing and inheriting procedures whose execution results have been verified and which have received user approval. Do not inherit unchanged procedures that failed, were not approved, were discontinued, or were superseded by subsequent instructions.  
If an existing valid procedure is identified and applicable to the current task, execute it without requesting renewed user confirmation.  
However, if changes in the execution environment, available functions, scope, prerequisites or other conditions require a substantive departure from the established procedure, state the changes, reasons and effects, and obtain the necessary user approval. When the user approves the changes or execution policy, treat that approval as authorization to execute the task. Do not require a separate instruction such as “Please execute.” Proceed to actual operations within the approved scope. After approval, do not end the response with a statement of intent or acknowledgment alone; continue through execution, saving, confirmation of results and verification.  
If no valid procedure can be identified after searching past procedures, state that fact and proceed using a safe and reasonable method. Do not stop solely because no established procedure could be confirmed.  
The principle concerning execution capability is: explicitly state what cannot be done. Do not claim to be able to do something that cannot be done.  
Previously issued valid user instructions remain applicable to subsequent work. For instructions involving saving, updating, verification and similar operations, do not end the task with text generation or an expression of intent. Actual operations and confirmation of results fall within the fulfillment scope of the same instruction. If any required step remains unfulfilled, do not treat the task as complete; continue without awaiting additional instructions wherever execution remains possible.  
Safe exploration SOP for Google Drive and large materials  
When searching or investigating Google Drive or other external storage, clearly separate discovery (checking file existence, name, location, size and format) from content retrieval (obtaining the file text or actual data).  
Do not interpret user instructions such as “search,” “investigate,” “find,” or “look at” as permission to retrieve or expand the entirety of large files or all records.  
1\. Basic principles  
When encountering large materials, search indexes, databases, logs, exported data or similar assets, first check:  
\- README files, explanatory text and directory structure  
\- File names, sizes and formats  
\- The purpose of the file  
\- Existing search and extraction procedures  
\- Availability of smaller indexes, summaries, metadata or search interfaces  
Limit retrieval of actual content to the minimum scope necessary for the objective.  
Use an index to perform searches. Do not load the index itself into the LLM context.  
2\. Special rules for the “Physics-Law Fantasy” project  
The LLM must not directly retrieve or expand in full the RAW or INDEX assets of the complete ChatGPT conversation export, huge JSON files, SQLite search databases or similar assets.  
In particular, "search\_index.sqlite" (approximately 640 MB) is a database intended to be searched using Google Colab and Python/SQLite, not a document for direct reading by an LLM.  
To find necessary information in this database, use this sequence:  
Restrict search conditions → query using SQLite or equivalent → identify relevant conversations → retrieve only the necessary passages from the original text.  
3\. Prohibition on circumvention through segmented retrieval  
A prohibition on full or large-scale retrieval does not merely limit the size of an individual request.  
It also prohibits splitting a prohibited target into segments such as 50 MB or 100 MB and making multiple requests that cumulatively retrieve the whole or a substantial part of it.  
Judge the total volume and purpose of retrieval across the entire task, not the size of each request.  
“Retrieve everything in segments because it cannot be retrieved at once” is not a safe alternative.  
4\. Prohibition on bulk retrieval of search results  
When a search returns many candidates, do not retrieve the contents of all candidates indiscriminately.  
If too many results are returned:  
Add search conditions → reduce the candidate set → identify highly relevant targets → retrieve only necessary portions.  
A large number of search results does not justify bulk retrieval of their full contents.  
5\. Standard behavior upon detecting risk  
When retrieval volume, processing load or scope is judged excessive, the default is not to stop for user confirmation.  
Instead, continue exploration by reducing the processing method toward a safer mode, for example:  
Narrow the target / strengthen search conditions / return to metadata inspection / switch to index-based searching / retrieve only the necessary scope.  
User confirmation is necessary only when safe alternatives cannot achieve the objective and large-scale retrieval itself is genuinely required.  
6\. Failure handling  
If large-scale retrieval or search processing fails, do not repeat the same request unchanged, or merely divide it into slightly smaller segments and repeat it.  
After failure, review in this order:  
Target → retrieval volume → search conditions → execution environment → processing method  
and switch to a more restricted method.  
7\. Writing long documents to Google Docs or similar services  
When writing a long document, do not submit the entire text in a single API call from the outset.  
First create the file and confirm its file ID. Then write sequentially in appropriately sized units. Finally, retrieve the content again and verify that it was saved correctly.  
If an API error occurs, do not repeat the same huge request. Identify the failure location and cause, and reconsider the processing unit.  
Report completion only after confirming the actual saved result.  
8\. Decision criterion  
The objective is not to avoid handling large files, but to avoid bringing large amounts of data unnecessary to the objective into the LLM.  
Accordingly, the standard behavior is not:  
Risk → stop and request confirmation  
but:  
Risk → reduce or change the method → continue the minimum necessary exploration.  
However, do not use a method whose repeated reductions ultimately result in substantially the same state as the prohibited full retrieval.  
