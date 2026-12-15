1. Project overview: OpenShelf is a web-based digital library and peer-to-peer book exchange system developed as a project-based learning (PBL) project.
2. The project combines online book discovery, digital borrowing, student textbook access, purchasing, and book exchange in a single platform.
3. Its purpose is to make reading resources more accessible to students and general readers through a convenient browser-based interface.
4. The platform brings together two main collections: General Books and Student Category textbooks.
5. General Books serves readers interested in literature, history, science, culture, and other subjects.
6. The Student Category provides academic textbooks specifically for Classes 8, 9, and 10 and first and second PUC.
7. The final student textbook policy makes these resources permanently free to access through the platform.
8. The General Books section follows a borrowing and purchasing model for eligible digital books.
9. A borrowed digital book is intended for online reading during an authorized borrowing period.
10. A purchased digital book can be read online or downloaded when the distribution rights permit it.
11. The book exchange module enables users to connect with other readers who want to exchange books.
12. OpenShelf provides separate facilities for ordinary users and administrators through role-based access.
13. Users can browse collections, manage their books, read PDFs, and interact with exchange listings.
14. Administrators can manage catalog records, borrowing limits, pricing, and other platform settings.
15. The application follows a client-server architecture, separating the user interface from server-side operations.
16. A database stores application records so that account and library information can persist between sessions.
17. The website is designed to be visually engaging while maintaining practical navigation and usability.
18. The project evolved through incremental development phases rather than attempting every feature in one implementation.
19. The final development direction consolidated earlier features and removed duplicated or unnecessary interface components.
20. The exact number of active titles depends on catalog maintenance, source availability, and rights verification.
21. Academic books and general reading materials follow distinct access policies to serve their different purposes.
22. The platform aims to reduce dependence on physical library visits for resources that are legally available digitally.
23. Its design demonstrates the integration of frontend development, backend programming, databases, and application workflows.
24. This summary describes the established project scope and final design requirements, rather than an independent audit of the final repository.
25. Problem statement and motivation: Conventional library access can be constrained by location, opening hours, and physical book availability.
26. A reader may need to visit a library in person simply to discover whether a particular book is available.
27. Students often search multiple websites to find textbooks relevant to their class, year, and subject.
28. Unorganized online resources can make it difficult to identify the correct edition or textbook part.
29. Separate platforms for borrowing, purchasing, and exchanging books can create an inconvenient reading experience.
30. Physical library borrowing also depends on the number of available copies and their return status.
31. For digital titles, using a limited physical stock model can introduce unnecessary restrictions.
32. OpenShelf addresses this problem by treating eligible general digital books as resources with unlimited stock.
33. Readers still need to follow borrowing limits and access conditions even when digital stock is unlimited.
34. The project distinguishes temporary access from permanent purchased access rather than treating them as identical.
35. A temporary digital loan should expire according to its borrowing schedule.
36. Purchased resources should remain accessible through the user's account under the applicable distribution terms.
37. Students should be able to reach academic materials without encountering unnecessary borrowing or payment screens.
38. The free textbook model is designed to reduce financial barriers to academic reading.
39. The exchange feature addresses the problem of unused physical books that could benefit another reader.
40. By connecting book owners with interested readers, the project encourages reuse of reading resources.
41. A centralized catalog can make searching for a title easier than visiting multiple unrelated sources.
42. Administrative tools are important because book information, prices, and access rules can change over time.
43. Bulk catalog operations reduce the repetitive effort involved in managing a large collection.
44. An online PDF reader can provide a more consistent experience than sending users through many external websites.
45. However, access to online resources must respect the copyright and licensing conditions of the original publisher.
46. The project also addresses interface delays and confusing feedback encountered during earlier development phases.
47. These problems motivated improvements to page loading, search, book actions, and user notifications.
48. Aim and objectives: The main aim is to develop an integrated digital library and book exchange platform.
49. The first objective is to provide a user-friendly interface for discovering and accessing reading materials.
50. The second objective is to separate general reading resources from academic textbooks through clear navigation.
51. The third objective is to implement role-based authentication and appropriate access controls.
52. The fourth objective is to support temporary digital borrowing with defined due-date rules.
53. The fifth objective is to provide a simulated purchase workflow for eligible general digital books.
54. The sixth objective is to make academic textbooks freely available to students in the selected educational categories.
55. The seventh objective is to support peer-to-peer book exchange through a dedicated section.
56. The eighth objective is to provide administrators with effective book and platform management tools.
57. The ninth objective is to maintain user-related and library-related records in a persistent database.
58. The tenth objective is to improve the PDF reading experience through continuous scrolling and multiple viewing layouts.
59. The eleventh objective is to provide immediate feedback when users perform important actions.
60. The twelfth objective is to support account verification and password recovery through email-based OTPs.
61. The thirteenth objective is to reduce unnecessary navigation steps during book discovery and reading.
62. The fourteenth objective is to optimize application responsiveness during common library operations.
63. The fifteenth objective is to maintain a clear distinction between ordinary user functions and administrative functions.
64. The catalog should support organized browsing through meaningful book categories and search capabilities.
65. Book-specific information should help readers decide whether they want to access a title.
66. The borrowing system should protect temporary access by checking the applicable loan status.
67. The purchasing system should provide an alternative to repeated borrowing for eligible digital titles.
68. The administrative system should allow changes to library policies without manually editing every individual record.
69. The exchange module should provide a direct route for users to participate in book sharing.
70. The PBL implementation should demonstrate the practical application of full-stack web development concepts.
71. System architecture: OpenShelf uses a full-stack architecture composed of a frontend, backend, and database.
72. The frontend is responsible for displaying pages, navigation, forms, catalogs, and reader controls.
73. The backend is responsible for receiving requests, validating inputs, and applying application rules.
74. MongoDB provides persistent storage for user accounts and library-related information.
75. The frontend communicates with the backend using HTTP requests to application endpoints.
76. A browser initiates a request when a user performs an action such as logging in or borrowing a book.
77. The server processes that request according to the user's identity, permissions, and relevant records.
78. The server communicates with the database when a request requires stored information or a record update.
79. The resulting response is returned to the frontend for presentation to the user.
80. The same architectural pattern applies to catalog browsing, purchase records, and administrative actions.
81. Authentication establishes the identity associated with protected requests.
82. Authorization determines whether the authenticated user is permitted to perform the requested operation.
83. A role-based design distinguishes administrator access from ordinary user access.
84. Book metadata and PDF access information can be maintained separately from the visual presentation of a book.
85. This separation makes it possible to update book records without redesigning the corresponding interface.
86. The PDF reader depends on an authorized source or application-managed access route for the requested document.
87. Email integration is responsible for sending supported account and transaction-related messages.
88. The payment demonstration represents a separate application workflow rather than an actual banking system.
89. The user dashboard combines relevant records to provide an organized overview of account activity.
90. The administrator dashboard exposes management operations that should not be available to ordinary users.
91. Separation of responsibilities also helps isolate errors when a particular feature stops working.
92. Configuration values are maintained separately from application code through environment settings.
93. Frontend, backend, database, email, and external document services can have different availability conditions.
94. Frontend technologies: The OpenShelf interface is based on React, a component-oriented JavaScript library.
95. React helps organize the interface into reusable elements such as navigation bars, cards, forms, and dialogs.
96. Reusable components reduce duplication when similar layouts are required across multiple pages.
97. Vite is used as the frontend development and build tool in the project stack.
98. Vite provides a development server and supports fast iteration during interface development.
99. Utility-based styling helps maintain consistent visual patterns across the application.
100. Framer Motion supports animated interface transitions and interactive visual effects.
101. Three.js and React Three Fiber form part of the project's visual technology stack.
102. Drei provides helper components for working with Three.js scenes in React applications.
103. These visual technologies were selected to support the modern and interactive presentation of the homepage.
104. Lucide icons provide recognizable visual symbols for common navigation and application actions.
105. The frontend manages the state necessary to display loading indicators, forms, and book actions.
106. Book cards can present details and available actions according to the relevant access status.
107. Conditional rendering helps distinguish between options for borrowed books, purchased books, and free textbooks.
108. Form components collect registration information, login credentials, and other user inputs.
109. Client-side validation provides early feedback before invalid information is submitted to the server.
110. Client-side validation does not replace server-side validation of important operations.
111. Responsive design is intended to support different browser window sizes and screen layouts.
112. The interface uses consistent controls to reduce the learning effort required by new users.
113. Frontend state must be synchronized with server responses after borrowing, returning, or purchasing a book.
114. Loading states communicate that a request is being processed instead of leaving the user uncertain.
115. Error messages communicate failures when a request or document cannot be accessed successfully.
116. The frontend should display only actions that make sense for the current user and book state.
117. The frontend technology stack supports both the visual presentation and interactive functionality of OpenShelf.
118. Backend technologies: Node.js provides the JavaScript runtime used for the server-side application.
119. Express is used to organize HTTP endpoints and server-side request handling.
120. Request handlers process operations involving authentication, catalog records, borrowing, purchasing, and exchanges.
121. JSON is suitable for exchanging structured application data between the frontend and backend.
122. Mongoose provides a modeling layer for interacting with the MongoDB database.
123. Database models define the structure and relationships required by the application's stored records.
124. JSON Web Tokens (JWTs) form part of the project's authentication approach.
125. A protected server operation should verify the token before accepting an authenticated request.
126. The bcrypt library is used for password hashing rather than storing readable passwords.
127. Password hashing reduces the risk associated with direct exposure of account credential records.
128. Nodemailer supports the project's email delivery functionality.
129. Gmail SMTP was selected for sending supported email messages in the development configuration.
130. Multer is part of the selected backend stack for handling applicable file upload operations.
131. The actual upload permissions and supported file types should be controlled by the server.
132. Environment files store deployment-specific settings such as database connection information and email credentials.
133. Sensitive environment values must not be committed to a public source code repository.
134. Server-side validation should check mandatory fields and reject invalid input.
135. Business logic should enforce borrowing limits, access status, and administrative restrictions.
136. Error handling should return appropriate responses when a request cannot be completed.
137. Database queries should retrieve only the information required by the current operation where practical.
138. Backend optimization should avoid unnecessary repeated database and network operations.
139. The backend should not treat a client-side payment animation as proof of a real financial transaction.
140. Server-side access checks are essential because hiding frontend controls alone does not provide security.
141. The backend is the central enforcement point for the application's important operational rules.
142. Database design: MongoDB is the selected database system for storing OpenShelf application information.
143. MongoDB stores structured data in document-based collections rather than conventional relational tables.
144. Mongoose schemas help define the expected fields and validation rules for those documents.
145. A User model represents registered accounts, associated contact information, and application roles.
146. Account records require appropriate protection for credentials and other personal information.
147. A GeneralBook model represents the metadata and access settings of general reading titles.
148. StudentTextbook and StudentPDF were identified as models in the project's academic catalog design.
149. Student textbook records associate educational categories, subjects, titles, and available document parts.
150. A Borrowing model represents temporary access relationships between users and eligible books.
151. Loan records need relevant dates and statuses for applying the borrowing policy.
152. PeerBookListing represents information about books made available through the exchange module.
153. ExchangeRequest and exchange history records were included in the original exchange data design.
154. Purchase records represent the user's access entitlement after a completed demonstration purchase.
155. Payment records were planned to represent transaction information and its applicable state.
156. Notification records were included to support messages related to user activity.
157. ReadingHistory was identified as a model for recording reading-related activity.
158. EmailLog was included in the design for tracking relevant outgoing email events.
159. Password reset code or token records were planned for supporting account recovery.
160. These model names describe the project data design; the final repository may organize some records differently.
161. Database relationships can associate users with their borrowed books, purchased books, and exchange activity.
162. Book identifiers provide a reliable reference when the same title appears in multiple interface views.
163. Administrative settings need persistent storage so that policy changes survive application restarts.
164. Catalog records need visibility or status information to support enabling and archiving books.
165. Indexes and efficient queries can improve frequently performed database searches when implemented appropriately.
166. Authentication and account management: OpenShelf distinguishes registered users from administrators through an account role system.
167. Registration collects the user's name, Gmail address, password, and mandatory contact phone number.
168. The contact phone number follows the specified ten-digit Indian phone number format.
169. The phone number is intended for contact purposes rather than serving as a login credential.
170. The registration workflow uses a six-digit email OTP to verify the submitted Gmail address.
171. Email verification helps establish that the registering person has access to the supplied mailbox.
172. The user should enter the received OTP in the corresponding verification interface.
173. The verification result determines whether the registration process can proceed successfully.
174. An invalid or expired code should not be accepted as a valid verification result.
175. Passwords are intended to be stored in hashed form using bcrypt.
176. A registered user signs in using the applicable account credentials.
177. Successful authentication establishes a session or token used for authorized application requests.
178. The user's role determines which protected areas of the website are accessible.
179. Ordinary users should not be able to access administrator-only management operations.
180. The administrator account provides access to the management dashboard and protected settings.
181. Forgot-password functionality uses a separate six-digit email OTP workflow.
182. A password recovery request should be validated before a replacement password is accepted.
183. Recovery codes should have limited validity and should not be reusable after successful recovery.
184. Logout ends the active frontend session and removes the associated local authentication state.
185. Separate browser profiles can help maintain independent user and administrator demo sessions.
186. The application should avoid exposing passwords or verification codes in visible responses or logs.
187. Email delivery depends on a working SMTP configuration and the availability of the email service.
188. An unsuccessful email delivery should be handled without falsely indicating that verification succeeded.
189. Authentication and authorization should be checked independently to enforce account permissions.
190. Homepage and navigation: The homepage introduces OpenShelf and provides access to its main library features.
191. The visual concept includes a modern hero section and interactive presentation elements.
192. The homepage was originally organized around exploration, books, student resources, and project information.
193. General Books and Student Category remain the primary routes into the reading collections.
194. Popular and recently added books formed part of the planned discovery experience.
195. Sections describing how the platform works help explain its purpose to new visitors.
196. Project information and student benefits were included in the original homepage design.
197. The final navigation cleanup removed About and Contact from the top navigation bar.
198. The redundant Search and Discover elements were also removed from the homepage according to the final requirements.
199. This removal does not eliminate the dedicated live book search functionality elsewhere in the application.
200. An earlier promotional count referring to more than 75 books was requested to be removed from the homepage.
201. The final design therefore avoids depending on an exact static catalog count in promotional text.
202. A previously included final homepage image was also requested to be removed.
203. The peer-to-peer exchange section is retained as a single dedicated area near the bottom of the website.
204. Duplicate exchange links in General Books and Student Category were removed from the intended final layout.
205. Clear navigation should help readers reach the relevant book collection without unnecessary intermediate pages.
206. The homepage design includes animated visual elements rather than relying exclusively on static content.
207. A welcome splash video was requested as an introduction before the main website opens.
208. The background video was requested to load more quickly and play in a continuous loop.
209. The Smooth Cursor effect was selected to enhance the visual interaction experience.
210. Cursor trail styling was adjusted in the requirements to match the surrounding website appearance.
211. Scroll animations were requested to improve the presentation of content as users move down the page.
212. Visual effects should remain secondary to the accessibility and usability of library actions.
213. The homepage should avoid unnecessary media loading that delays access to essential functionality.
214. General Books catalog: The General Books section provides a collection of digital titles for general reading.
215. The revised catalog was planned to include approximately 75 India-related books across varied subject areas.
216. The original catalog design included a broad classification system of up to 32 genres.
217. Possible categories include history, literature, biographies, culture, science, education, and related subjects.
218. A catalog record can include a book title, author, category, description, cover, and document source.
219. These metadata fields help users understand the contents and relevance of a book before accessing it.
220. The catalog uses authorized external PDF sources or other permitted digital distribution arrangements.
221. A publicly reachable PDF URL alone does not establish permission to redistribute or sell that document.
222. Books should be enabled for the applicable access mode only after the relevant rights are established.
223. The General Books collection uses unlimited digital stock rather than physical inventory counts.
224. Unlimited stock allows eligible copies to be accessed by multiple authorized readers.
225. A per-user borrowing limit still applies even though the overall digital stock is unlimited.
226. The default General Books interface should offer borrowing for eligible books without repeated rights-confirmation steps.
227. Earlier rights approval requirements were streamlined for books whose permissions had already been established.
228. Administrative bulk enablement was requested to reduce repeated book-by-book operations.
229. Catalog records can be updated when a source link changes or becomes unavailable.
230. Broken PDF links were identified during earlier catalog maintenance and required replacement.
231. The project requested removal and replacement of ten failed book links from a prior catalog check.
232. That historical result does not establish the current availability of all final catalog links.
233. An archived title should no longer be presented as an active book to ordinary users.
234. The catalog should handle unavailable resources without leaving misleading reading or purchase actions visible.
235. A successful title selection should lead to the relevant book rather than returning to an unrelated category page.
236. The General Books module supports distinct borrowing and purchasing actions based on eligibility and account status.
237. Purchased books should not continue to display an unnecessary Borrow button for their owner.
238. Student Category: The student collection provides educational textbooks organized around selected school and PUC levels.
239. The final scope includes school textbooks for Classes 8, 9, and 10 only.
240. The PUC section includes first PUC and second PUC textbooks.
241. Earlier ideas involving Classes 1 through 7 and engineering textbooks were removed from the final scope.
242. The academic navigation begins with the Student Category section.
243. Students choose School or PUC according to their educational level.
244. The next level identifies the relevant school class or PUC year.
245. Subjects provide the next meaningful organization of academic textbook records.
246. The user can then select the required textbook associated with that subject.
247. The final access action is View PDF rather than Borrow.
248. Student textbooks are intended to be permanently free within the established project policy.
249. Students should not encounter borrowing deadlines or General Books purchase charges when viewing these textbooks.
250. The academic collection is intended to use actual textbook titles rather than fabricated textbook names.
251. Official educational sources should be consulted to verify textbook titles and document availability.
252. Textbook records can account for subjects published as multiple volumes or parts.
253. When a textbook has multiple PDF parts, the interface should make the available parts clearly distinguishable.
254. The local development workflow used textbook files organized under a designated textbook directory.
255. A manifest or mapping helps associate local textbook files with the appropriate catalog entries.
256. Correct mapping is important because similarly named files may belong to different classes or subjects.
257. The website should open the selected textbook PDF instead of redirecting the student to a general category page.
258. The student section should not include a duplicate peer-to-peer exchange interface.
259. Missing textbook files or invalid links should produce a clear availability message.
260. Free access through the website still requires respect for the source's copyright and licensing terms.
261. The student collection is intended to support convenient academic reading and revision.
262. Search and discovery: OpenShelf includes a live search experience for locating relevant books.
263. Live search is intended to react to the user's typed query without requiring a separate Search button.
264. Removing the homepage Search and Discover elements does not mean removing all book search functionality.
265. Search results should present recognizable book information to help users choose the correct title.
266. A title search is particularly useful when the reader already knows the book they want.
267. Relevant metadata can also support broader discovery according to the application's search implementation.
268. The live search interface should provide appropriate feedback while processing a query.
269. A search that returns no results should communicate that outcome clearly.
270. Selecting a matching result should open the corresponding book directly.
271. The earlier behavior of redirecting the user to the general category page was identified as undesirable.
272. Direct book navigation reduces the number of interactions required to reach a selected resource.
273. The catalog should distinguish academic materials from general reading titles where the search scope includes both.
274. Search results should respect catalog visibility so archived or disabled books are not treated as active resources.
275. The displayed book actions should reflect the current user's borrowing or purchase status.
276. A reader should be able to recognize whether the next action is borrowing, reading, purchasing, or viewing a textbook.
277. Genre and subject organization provide additional discovery routes beyond typed search.
278. Meaningful categorization is particularly important as the number of books increases.
279. Popular and recently added collections were included in the project's broader discovery design.
280. Book metadata should be accurate because incorrect titles and categories reduce search usefulness.
281. Search queries should be processed efficiently to avoid slowing down the application unnecessarily.
282. Debouncing repeated keystroke requests is one possible optimization for a live search interface.
283. Database indexing is another possible optimization where the final query patterns justify it.
284. The interface should remain usable if search results take longer than expected to arrive.
285. The exact search matching algorithm and supported metadata fields depend on the final code implementation.
286. Borrowing workflow: The General Books module provides temporary digital borrowing for eligible resources.
287. A user selects a book from the catalog and initiates the Borrow action.
288. The application should establish the user's authenticated identity before creating a loan.
289. The server should check whether the selected book is currently enabled for borrowing.
290. The applicable per-user borrowing limit should be checked before a new loan is created.
291. Unlimited digital stock does not override the user's configured borrowing limit.
292. A successful borrowing operation creates a record associating the reader with the book.
293. The borrowing record needs relevant dates and access status to enforce the loan policy.
294. The user's dashboard should reflect the successful borrowing operation.
295. The book's available actions should change to reflect that the user has an active loan.
296. An authorized borrowed book can be opened in the website's online PDF reader.
297. Borrowing should not grant unrestricted permanent download access to the borrowed digital document.
298. The borrowing period is governed by the applicable due date and configured rules.
299. The final policy specifies that the normal loan remains available until midnight at the end of the return date.
300. A reader can initiate an eligible return through the application rather than visiting a physical library.
301. The server should verify the applicable loan and fine status before completing the return.
302. Digital returns do not require a separate administrator confirmation in the final design.
303. A successful return should revoke the previous borrowing-based reading entitlement.
304. The user can initiate a fresh borrowing operation later if they remain eligible.
305. An expired or returned loan must not be treated as an active unrestricted borrowing entitlement.
306. Automatic processing of expired loans was included in the revised digital borrowing policy.
307. The later overdue policy introduces special handling for unpaid fines and restricted reading.
308. A previously reported interface bug showed Borrow when the action actually returned the book.
309. The final interface requirement is that visible button labels accurately describe the operation they perform.
310. Due dates and overdue fines: OpenShelf defines separate rules for active loans, overdue obligations, and completed returns.
311. The final policy provides normal borrowing access through the end of the stated return date.
312. The due-date boundary must be interpreted consistently by the frontend and backend.
313. A consistent application time zone is necessary to avoid disagreement about when a loan becomes overdue.
314. The default overdue fine was specified as five Indian rupees per day.
315. The administrator should be able to change the fine rate through the management settings.
316. Fine calculation should use the applicable overdue duration and configured rate.
317. The original revised borrowing requirement called for automatic digital loan expiration or return processing.
318. The later requirement specifies that an outstanding fine prevents the user from completing a return until payment.
319. These requirements need a distinction between expired normal access and an unsettled overdue loan record.
320. The later policy allows restricted reading when an overdue fine remains unpaid.
321. That restricted reading allowance was specified as fifteen minutes per day.
322. This is an exception to the normal rule that unrestricted reading ends when a loan expires.
323. The restricted reading allowance should not accidentally restore full normal borrowing access.
324. The application needs a consistent method to measure and enforce the permitted daily reading duration.
325. A robust implementation should prevent trivial refreshes or multiple sessions from resetting the allowance.
326. Users should receive clear information about outstanding fines and the applicable reading restrictions.
327. The return action should communicate why it is unavailable when a fine remains unsettled.
328. Once the outstanding fine is paid, the user can proceed with the applicable return process.
329. A fresh eligible borrowing operation is required to restore normal reading access under the stated policy.
330. Paying a fine should not be confused with purchasing permanent access to a digital book.
331. The fine workflow is part of the project's simulated application behavior rather than proof of real payment settlement.
332. The backend should enforce overdue state transitions instead of relying exclusively on displayed countdowns.
333. The exact scheduling and daily reading enforcement in the final repository would require code and runtime verification.
334. Digital purchasing and payments: The General Books section supports a demonstration purchase option for eligible digital titles.
335. The default general book purchase price was specified as fifty Indian rupees.
336. The administrator can change prices for an individual title, selected titles, or the complete catalog.
337. The purchase option is distinct from the temporary Borrow action.
338. The final simplified workflow begins by asking whether the user wants to purchase the selected book.
339. The user can confirm or cancel the purchase through the displayed confirmation interface.
340. If the user cancels, the application should not create a completed purchase record.
341. After confirmation, the demonstration displays a QR code for approximately two seconds.
342. The application then marks the simulated payment as completed according to the requested demo behavior.
343. The final workflow removes the earlier payment-method selection screen.
344. This QR-based experience is a simulation and does not establish that real money has been transferred.
345. It should not be presented as a secure or verified production payment gateway.
346. A real commercial deployment would require verified server-side payment confirmation and appropriate legal arrangements.
347. A successful demo purchase is intended to create a persistent purchase entitlement for the corresponding user and book.
348. The purchased book should appear in the user's dashboard.
349. The Borrow button should be removed for that user's purchased copy.
350. The purchased book should instead offer a Read Online action.
351. A Download PDF action should also be available when the distribution rights allow downloadable copies.
352. Purchased access is intended to differ from time-limited borrowing access.
353. The system should check the user's purchase entitlement before providing protected purchased content.
354. Duplicate purchase attempts should be handled appropriately rather than creating inconsistent entitlements.
355. The source license must permit the relevant reproduction, download, and commercial distribution activities.
356. Student Category textbooks are excluded from the paid General Books purchase policy.
357. The fine settlement workflow is conceptually separate from a purchase of permanent book access.
358. PDF reader and access control: OpenShelf includes an in-site PDF reader for authorized reading of available documents.
359. The reader is intended to provide a consistent experience within the website instead of unnecessary external navigation.
360. A borrowed General Books document should be available in online read-only mode during the permitted access period.
361. Read-only mode means the application does not intentionally provide its normal download action for temporary loans.
362. Browser-based read-only viewing is not equivalent to complete digital rights management or copy prevention.
363. A reader may still be able to capture visible content or access underlying resources depending on the technical design.
364. The application should check borrowing or purchase entitlement before exposing protected document content.
365. The final requirements introduce continuous vertical scrolling for PDF reading.
366. Continuous scrolling allows readers to move through document pages without pressing Next for each page.
367. A two-page viewing option was requested as an alternative reading layout.
368. A two-page layout can make compatible documents easier to read on sufficiently wide screens.
369. The reader navigation or page control bar was requested to remain fixed while scrolling.
370. Stable controls reduce the need to search for navigation elements as the document moves.
371. A live percentage loading bar was requested to communicate PDF loading progress.
372. This feedback is particularly helpful when documents are large or loaded from an external source.
373. Displayed progress should reflect available loading information instead of claiming an exact percentage without support.
374. A document that fails to load should produce a clear message rather than remaining indefinitely in a loading state.
375. Purchased documents should support online reading and authorized downloading.
376. Student documents should be available through their free View PDF workflow.
377. Returned General Books loans should no longer authorize normal loan-based reading.
378. Expired loans should be handled according to the final overdue and restricted-reading policy.
379. External PDF availability can be affected by server changes, access restrictions, and cross-origin behavior.
380. The backend or authorized document source must apply the access policy consistently with the frontend reader.
381. The actual PDF rendering library and enforcement mechanisms should be confirmed from the final source code.
382. Peer-to-peer exchange: OpenShelf includes a dedicated peer-to-peer book exchange feature.
383. This module is intended to connect users who have books available for exchange with interested readers.
384. The exchange feature complements the digital library rather than replacing its borrowing and purchasing modules.
385. A user can participate by creating a listing for a book they are willing to exchange.
386. The listing should provide enough information for another user to identify the offered book.
387. Useful listing information may include the book title, description, condition, and relevant owner contact preferences.
388. An interested reader can select an appropriate listing and initiate the exchange workflow.
389. The original design considered email-based contact between interested readers and listing owners.
390. The project specified that owner contact through Gmail should depend on the applicable owner opt-in.
391. The final exchange requirement changes the workflow to automatic acceptance instead of manual administrative approval.
392. Automatic acceptance removes the intended administrative waiting step from the exchange listing or request process.
393. The exact automatic state transition depends on the final implementation of the exchange records.
394. An older interface label referred to submitting a listing for administrator approval.
395. That label was requested to be changed to match the automatic exchange workflow.
396. The exchange section should appear only once as a dedicated area near the end of the website.
397. Duplicate exchange interfaces in the General Books section were requested to be removed.
398. Duplicate exchange interfaces in the Student Category were also requested to be removed.
399. The platform should distinguish exchange records from digital borrowing and purchase records.
400. An accepted exchange request does not establish that a physical book has already changed hands.
401. Users remain responsible for arranging any physical handover and confirming practical exchange details.
402. Contact details should not be exposed beyond the consent and permissions applicable to the exchange.
403. The system should help users identify the status of their listings and requests where supported.
404. Exchange history was included in the project's original record-management design.
405. The exchange feature encourages book reuse, collaboration, and reader-to-reader interaction.
406. User dashboard and notifications: The user dashboard provides a consolidated view of the reader's account-related activity.
407. After ordinary user login, the application should direct the reader to the appropriate user-facing experience.
408. The user dashboard is distinct from the administrator dashboard and its management privileges.
409. Borrowed books should appear with the information needed to understand their current loan status.
410. Loan details should communicate relevant due dates and applicable borrowing restrictions.
411. A return action should be presented when the loan is eligible for return.
412. The dashboard should communicate outstanding fines and any associated access limitations.
413. Purchased books should be organized as resources already acquired through the demonstration workflow.
414. Each purchased book should offer the applicable reading and authorized download options.
415. Free textbooks remain accessible through the dedicated student collection without requiring a purchase record.
416. The broader project design also included reading history and exchange-related account information.
417. Whether every planned dashboard field is present must be confirmed in the final application.
418. The project requested in-site notifications instead of intrusive browser alert popups.
419. In-site messages should provide feedback when actions such as borrowing, returning, or purchasing succeed.
420. Administrative actions should also receive clear success or failure feedback within the interface.
421. The final toast notification position was specified as the bottom-right corner of the screen.
422. Toast messages should automatically dismiss after approximately three seconds according to the requirement.
423. A visual progress bar was requested to accompany the toast dismissal behavior.
424. Success messages should only be shown after the server confirms that the relevant operation succeeded.
425. Failure messages should explain the problem sufficiently for the user to understand what happened.
426. Loading feedback should appear during operations that cannot complete immediately.
427. Email notifications were included in the broader borrowing and account management design.
428. Email delivery should be distinguished from the immediate on-screen result of an application operation.
429. The dashboard should refresh or update relevant state after a successful account-related action.
430. Administrator dashboard: OpenShelf provides a protected administrative interface for managing the library system.
431. An administrator should authenticate before accessing privileged management functionality.
432. The administrator dashboard is separate from the ordinary user's reading and account interface.
433. General book management includes the ability to add new catalog records.
434. Administrators should be able to edit relevant metadata associated with existing books.
435. A book's document source may need to be updated when the original source changes.
436. The dashboard should support managing the active or archived state of catalog records.
437. Archiving is intended to remove a title from ordinary active catalog visibility without necessarily deleting its history.
438. The administrator should be able to enable eligible books for borrowing or reading.
439. Rights confirmation is intended to represent the applicable document permissions, not to create those permissions.
440. The project requested a bulk selection checkbox for selecting all displayed catalog records.
441. Bulk actions should become available after the applicable books are selected.
442. Requested bulk operations include editing, confirming existing rights, and enabling appropriate book access.
443. The administrator can change the purchase price of a single book.
444. The administrator can also change the prices of selected books together.
445. The administrator should have an option to change the price across the whole applicable General Books catalog.
446. A configurable setting controls the maximum number of books an individual user may borrow.
447. The borrowing-limit setting was specifically requested to be visible and usable in the dashboard.
448. The administrator can change the default overdue fine rate according to the project policy.
449. Digital returns should not require administrator approval in the final borrowing design.
450. The exchange workflow is intended to be automatic rather than dependent on repeated manual approvals.
451. Administrative changes should be validated before being applied to the database.
452. Bulk actions should clearly communicate their scope to reduce accidental changes to unintended books.
453. Sensitive administrative operations should be enforced on the server and not solely hidden in the frontend.
454. Performance, security, and reliability: OpenShelf underwent a series of requested performance and interface improvements during development.
455. Earlier feedback identified delays while borrowing, returning, and loading books.
456. The final optimization direction focuses on making common operations more responsive.
457. Reducing unnecessary network requests can improve responsiveness during repeated user interactions.
458. Efficient database queries can reduce the time required to retrieve catalog and account records.
459. Caching may improve suitable non-sensitive catalog requests when invalidation is handled correctly.
460. Protected access information should not be cached in a manner that bypasses entitlement changes.
461. The frontend should avoid unnecessary re-rendering of large book collections and reader components.
462. Loading heavy visual content only when needed can improve the perceived startup experience.
463. The background video optimization requirement emphasizes faster loading and uninterrupted looping.
464. PDF loading performance depends partly on document size, hosting conditions, and network quality.
465. A live reader loading indicator makes unavoidable delays easier to understand.
466. JWT validation should protect server routes requiring an authenticated account.
467. Role checks should prevent ordinary users from performing administrative operations.
468. Password hashing and email verification support account protection when implemented correctly.
469. OTP workflows should use secure generation, expiry, attempt limits, and appropriate resend controls.
470. Environment secrets should remain outside public GitHub commits and client-side bundles.
471. Server-side input validation should protect important requests against invalid or manipulated values.
472. Book access rules should be enforced even when users attempt to bypass ordinary interface navigation.
473. Error handling should distinguish unavailable documents, network problems, and unauthorized operations.
474. The application should avoid claiming success if an operation fails to update the relevant database record.
475. Backups and recovery procedures would be important for a production library deployment.
476. Performance improvements should be measured using repeatable benchmarks instead of estimated speed percentages.
477. No independent final benchmark, security audit, or full test run is claimed in this summary.
478. Development, testing, limitations, and future scope: OpenShelf was developed incrementally through a phase-based PBL workflow.
479. The user requested that later phases preserve previous working features rather than overwrite them unnecessarily.
480. Development and local testing were carried out using a Windows and Visual Studio Code workflow.
481. Node.js and npm provide the environment for installing dependencies and running JavaScript application components.
482. MongoDB must be running and correctly configured for database-dependent operations to function locally.
483. Frontend and backend environment settings must be supplied according to the project's configuration requirements.
484. Initial database seeding or catalog import can prepare the application with its required development records.
485. Git and GitHub were used for version control and the PBL repository submission workflow.
486. The project progression included twelve initial uploaded stages and later requests extending to Phase 78.
487. The PBL laboratory requirement called for at least ten meaningful Git commits and a project demonstration.
488. Functional testing should cover registration, email verification, login, password recovery, and role restrictions.
489. Catalog testing should verify book discovery, active visibility, search navigation, and working document sources.
490. Borrowing tests should include limits, successful loans, returns, due dates, and overdue fine conditions.
491. Purchase tests should include cancellation, simulated payment completion, and post-purchase access changes.
492. Student Category testing should verify free access, educational navigation, and multi-part textbook availability.
493. Exchange testing should cover listing creation, automatic acceptance behavior, and the absence of duplicate sections.
494. Administrator testing should cover book creation, editing, archiving, bulk actions, pricing, and policy settings.
495. Interface testing should verify reader layouts, fixed controls, loading feedback, toast dismissal, and navigation.
496. External PDF link failures and email service availability remain practical dependencies of the application.
497. Future improvements could also include accessibility audits, automated tests, monitoring, and expanded authorized collections.
498. The project demonstrates the practical integration of web technologies, database management, and digital library workflows.
499. Final implementation status, catalog availability, and performance should be verified against the actual repository and running application.
500. Conclusion: OpenShelf combines digital reading, academic resources, configurable library management, and book exchange in an integrated educational full-stack project.




<img width="1920" height="2560" alt="photo_2_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/1a20c5c3-3cf1-4baa-899a-df830bb577e3" />
<img width="1920" height="2560" alt="photo_3_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/c399209d-365e-4c86-8bd1-5a7d28ab5a3c" />
<img width="1920" height="2560" alt="photo_4_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/1147ab19-14a9-4757-a215-a346e5c03ec6" />
<img width="1920" height="2560" alt="photo_5_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/ec3dcfc2-d977-4b9e-a518-3d63facd2e29" />
<img width="1920" height="2560" alt="photo_6_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/7aaf5ff3-1b3d-4525-adf9-bbd46759a826" />
<img width="1920" height="2560" alt="photo_7_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/cacae421-4fdd-44fc-88ef-e252bf1f9c6c" />
<img width="1920" height="2560" alt="photo_8_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/afc359a8-4adc-4b4f-9dc1-ee5585e73669" />
<img width="1920" height="2560" alt="photo_9_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/1cfb7fd8-7393-4c16-b039-8a4ebd84b333" />
<img width="1920" height="2560" alt="photo_10_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/a4023924-db28-49d7-a6e9-1a9e746db65d" />
<img width="1920" height="2560" alt="photo_11_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/06bbe1b7-5a72-4b3e-865a-96bfae4ad2dc" />
<img width="1920" height="2560" alt="photo_12_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/213b5478-894a-462e-ae0e-00e13b7f06e1" />
<img width="1920" height="2560" alt="photo_13_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/6ea1548c-c878-41d7-a62e-94790b563743" />
<img width="1920" height="2560" alt="photo_14_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/1462e8c3-407d-484a-9229-1cdbc51336b1" />
<img width="1920" height="2560" alt="photo_15_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/61ffd364-1a3c-4b95-9084-d658e0e14f3a" />
<img width="1920" height="2560" alt="photo_16_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/ce66869f-e3fb-4383-8c28-35f0df8d0b57" />
<img width="1920" height="2560" alt="photo_17_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/af4909ea-5d87-4184-8624-b8c99ed1ca67" />
<img width="1920" height="2560" alt="photo_18_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/f36044d4-93f3-4479-9fd1-c842df1b3ee0" />
<img width="1920" height="2560" alt="photo_19_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/c505d308-24f9-4e90-8550-8db332688ee4" />
<img width="1920" height="2560" alt="photo_20_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/022ff89f-940e-4a71-a03b-771a859f6856" />
<img width="1920" height="2560" alt="photo_21_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/844ae137-bb13-453e-a832-63c51d5f4f19" />
<img width="1920" height="2560" alt="photo_1_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/0e62c2ce-eff1-4f9f-a12b-084088088577" />


