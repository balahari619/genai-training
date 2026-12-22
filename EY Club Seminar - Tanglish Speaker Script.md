# Bits, Bots and Brains — Tanglish speaker script

**Bala Hari M · EY Club opening · SNS College of Technology**

Spoken lines are in quotes. Italic lines are your stage cues. The 30-minute teaching block includes questions and board work. Keep a timer in Presenter View. Open the activity at **30:00**, switch to the repair task at **36:00**, and show the reveal at **42:00**. Students can use paper or their phone notes.

## Slide 1 — AI gave you working code. Would you ship it? · 00:00–03:00

> Good morning, everyone. EY Club opening-ku enna invite pannina faculty members-kum, indha event-ai organise pannina student team-kum romba nandri. Club start panra students ellarukkum congratulations! Naan Bala Hari. Thoughtworks-la GenAI Consultant-ah work panren.
>
> Oru familiar situation-la start pannalaam. AI-kitta oru function ezhudha sollreenga. Code clean-ah irukku. Explanation-um confident-ah irukku. Sample input run panninaa pass aagudhu. Ippo unga teammate ketkaraanga, “Idhai production-ku anuppalaama?” Neenga enna solluveenga?

*At 00:50, ask for hands. Pause after each question and take one or two answers.*

> Project-ukko coding problem-ukko AI use pannirukkeengalaa? Kai thookunga. AI kudutha code first test-la pass aagi, vera input-la fail aana experience irukkaa? Yaaravadhu ten seconds-la solla mudiyumaa? Endha case-ai sample miss pannuchu?

*If the room is quiet, offer this example.*

> College event registration page-ai imagine pannunga. Student Register button-ai oru murai click panraanga. Everything works. Aanaa slow connection-la marubadiyum click panninaa, rendu registrations create aagudhu. First click work aagudhu-nu check pannom. Second click-ku enna aaganum-nu yosichirundhaa, indha bug-ai pidichirukkalaam.
>
> Innaikku namma oru familiar DSA problem-ai vechu indha review process-ai paarkkalaam. Adhukku appuram neenga pairs-la oru proposed solution-ai review panni, adhu fail aagura input-ai kandupidippeenga.

## Slide 2 — What would make you trust the code? · 03:00–07:00

> Naan code review pannumbodhu first kekkara kelvi idhudhaan. “Indha input vandhaa system enna seiyanum?” College event example-kku thirumba povom. Orey student, orey event-ku Register-ai rendu murai azhuthinaa, ethana registration records irukkanum? Onnu. Ippo namakku check panna mudiyura oru rule irukku.
>
> Adutha kelvi, “Program enna remember pannanum?” Student ID mattum store panninaa, andha student vera event-ku register pannumbodhum duplicate-nu ninaikkalaam. Event ID mattum store panninaa, adutha student register pannumbodhu kooda reject aagalaam. Indha rule-ku namakku student ID-um event ID-um serndhu venum.

*Around 05:00, give neighbours 30 seconds. Invite someone to give an exact input and expected result for each case.*

> Neenga unga neighbour-kitta rendu cases discuss pannunga. Orey student rendu different events-ku register panraanga. Aduthu, rendu different students orey event-ku register panraanga. Seats available-nu vechuppom. Rendu cases-layum enna nadakkanum?

*Both registrations should succeed in each case. Around 06:00, write `student ID` and `event ID` side by side.*

> Rendu fields-aiyum serthu oru key-ah use pannalaam. Student maarinaalum key maarum. Event maarinaalum key maarum. Rendum same-na dhaan repeated registration. Oru ordinary sample-la different implementations ore answer kudukkalaam. Endha input-la avanga answers maarudho, andha input review-ku useful.
>
> Idhe approach-ai Two Sum-la try pannuvom. First enna return pannanum-nu decide pannuvom. Appuram enna store pannanum-nu paarkkalaam.

## Slide 3 — Two Sum starts with a precise rule · 07:00–12:00

> Screen-la naalu values irukku. Two, seven, eleven, fifteen. Target nine. Rendu different positions select pannanum. Andha positions-la irukkura values add panninaa nine varanum. Inga positions-ai one-la irundhu count panrom. Twenty seconds eduthuttu, function exact-ah enna return pannanum-nu ezhudhunga.

*Pause for 20 seconds. Ask for the values first, then the positions.*

> Two plus seven equals nine. Andha values irukkura positions one and two. Function return pannradhu `(1, 2)`. Interview-la values kekkaraangalaa, positions kekkaraangalaa-nu first confirm panninaa implementation clear-ah irukkum.
>
> Ippo “different positions” important-ah irukkura oru case paarkkalaam. List-la ore oru three irukku. Target six. Three plus three six dhaan. Appo position one-ai rendu murai use pannalaamaa?

*Pause for an answer. Put `[3]` and `[3, 3]` on the board. Ask a student to point to the distinct positions.*

> First list-la ore oru position dhaan irukku. Second list-la same value rendu different positions-la irukku. So `[3, 3]`-ku positions one and two valid. `[3]`-ku pair illai. Innaikku pair illainaa `None` return pannuvom-nu agree pannikkalaam.

*At 10:45, ask someone to restate the rule. If time allows, ask for the zero-based answer to the original example.*

> Zero-based indexing use panninaa original answer zero and one. Multiple pairs work aanaa, caller-ku edhaavadhu valid pair podhumaa, particular order-la first pair venumaa-nu clarify pannanum. Ippo rule clear. Mudhalla easy-ah explain panna mudiyura solution-ai kandupidippom.

## Slide 4 — Start by checking pairs · 12:00–17:00

> Same values. Indha murai target twenty-six. First two-ai eduthukkonga. Adhai seven, eleven, fifteen-oda pair pannuvom. Moonum target-ai reach pannala. Next seven-ai eleven-odavum fifteen-odavum check pannuvom. Adhuvum work aagala. Last-ah eleven plus fifteen. Adhu twenty-six.

*Write or dictate the six value pairs: `(2,7)`, `(2,11)`, `(2,15)`, `(7,11)`, `(7,15)`, `(11,15)`. Ask the room to count them and say where the inner loop starts.*

> First value-ku moonu checks. Second-ku rendu. Third-ku onnu. Total six. Inner loop-ai current position-ku adutha position-la start panninaa orey position-ai rendu murai use panna maattom. Orey pair-ai reverse order-la marubadiyum check panna vendiyadhum illai.
>
> `n` values irundhaa, worst case-la `n(n−1)/2` pairs. Adhaan `O(n²)` time, quadratic. Answer kidaicha udane return panrom-nu vechaa, sila loop variables mattum podhum. Extra space `O(1)`.

*At about 15:00, ask for the best and worst cases.*

> First check-le answer kidaichaa easy-ah mudinjidum. Answer last-la irundhaalum, answer-e illainaalum, ellaa pairs-aiyum check panna vendi varalaam. Ippo input hundred-la irundhu two hundred-aana, work roughly evlo increase aagum? Twice-aa, four times-aa?

*Give students 20 seconds before giving both counts.*

> Hundred values-ku 4,950 pairs. Two hundred values-ku 19,900. Kittathatta four times. Idhanaala faster solution thedrom. Aanaa indha simple solution useful. Small inputs-la idhai reference-ah vechu faster algorithm correct-ah irukkaa-nu check pannalaam.

## Slide 5 — A hash map remembers earlier positions · 17:00–23:00

> Thirumba target nine. Current value seven-na, partner ennavo guess panna thevai illai. Nine minus seven equals two. Namakku exactly two venum. Adhu already vandhirukkaa-nu epdi quick-ah check pannalaam?
>
> Empty map-la start pannuvom. Position one-la value two. Adhukku seven thevai. Map empty, so seven kidaikkala. Ippo two-ai key-ahvum, position one-ai value-ahvum store panrom. Adutha position-la seven. Seven-ku two thevai. Map-la two irukku. Adhoda position one. So answer one and two.

*Point to `{2: 1}`, then to the current value and the complement. Ask why a plain set is insufficient if the function must return positions.*

> Set vechaa “two already vandhudhaa?”-nu theriyum. Map vechaa “endha position-la vandhuchu?”-num theriyum. Namakku return panna vendiyadhu positions, so andha detail useful.
>
> Innum oru important step. Mudhalla lookup. Adhukku appuram dhaan current value-ai store pannanum. `[3]`-la current three-ai munnadi store pannittaa, adhe position-ai complement lookup thiruppi kuduthidum. `[3, 3]`-la first three store aagum. Second three lookup pannumbodhu first position dhaan kidaikkum. Idhu valid.

*At about 20:00, ask a volunteer to trace `[3, 3]`, target 6. If CS Visually is already open, you can spend up to 90 seconds on that trace. Otherwise write `[8, 1, 6, 3, 4]`, target 10, and give the room 40 seconds.*

> Indha extra example-la eight-ku two, one-ku nine, six-ku four, three-ku seven thevai. Ovvoru lookup-um miss aagudhu, so paatha value-oda position-ai store panrom. Four varumbodhu six thevai. Six already position three-la irukku. Answer positions three and five.
>
> Hash map lookup expected `O(1)`. Orey murai input-ai pass panradhaala expected time `O(n)`. Worst case-la `n` different values-ai store pannalaam, so extra space `O(n)`. Input romba small-ah irundhaa, illa memory tight-ah irundhaa, simple scan-um reasonable. Approach choose pannumbodhu indha trade-off-ai explain panna mudiyanum.

## Slide 6 — A passing sample is one data point · 23:00–28:00

> Ippo AI indha hash map code-ai ezhudhiyirukku-nu vechuppom. Normal sample pass aagudhu. `[3, 3]` and `[3]` rendu inputs-kum target six. First input-oda correct answer enna? Second input-oda correct answer enna? Ovvoru test-um endha mistake-ai pidikkum? Oru minute yosichu paarunga.

*Give 45–60 seconds. Take the expected output first, then the reason.*

> `[3, 3]`-ku positions one and two. Code duplicates-ai remove pannittaa, valid pair-aiye izhandhudum. `[3]`-ku `None`. Lookup-ku munnadi current value-ai insert panninaa, same position-aiye match pannidalaam.
>
> Code oru pair return panninaa, rendu positions-um input-kulla irukkaa? Rendum different-aa? Andha values target-ku add aagudhaa? Indha checks-ai test-la easy-ah ezhudhalaam.

*Around 25:30, give students a minute to invent one more case. Take two answers if time allows.*

> `[1, 2]` with target ten oru useful case. Rendu positions irundhaalum pair kidaikkaadhu. Loop mudinja appuram `None` varanum. Innoru case `[0, 0]`, target zero. Answer both positions. Code zero-ai missing value-nu eduthukkittaa, indha test adhai kaattum.
>
> AI-kitta code mattum kekkaama, “Ovvoru iteration mudiyumbodhum program enna remember pannudhu? Oru plausible wrong solution endha input-la different answer kudukkum?”-nu kelunga. Appuram expected output-ai neengale work out pannitu compare pannunga.
>
> Ippo indha same review process-ai pudhu problem-la neenga try panna poreenga.

## Slide 7 — Your turn to review a proposed solution · 28:00–30:00

> Pakkathula irukkura person-oda pair aagikkonga. Oruthar proposed solution-ai trace pannunga. Innoruthar problem rule-ai check pannunga. Moonu per irundhaa, third person time paathu rendu outputs-ai note pannalaam. Paper illa phone notes podhum.
>
> First six minutes example-ai trace pannuvom. Next six minutes oru failing test kandupidichu, fix sketch panni, boundary case-ai check pannuvom. Last three minutes-la answer-ai compare pannuvom. Full code ezhudha thevai illai. Sila lines pseudocode podhum.
>
> Oru pair-kitta unga test-ai share panna solluven. Appo moonu things sollunga. Input enna, proposal enna output kudukkum, problem rule-padi enna output varanum.

*Let pairs form. At 30:00, advance to slide 8 and start the activity timer.*

## Slide 8 — Predict the duplicate alerts · 30:00–36:00

**30:00–31:00 · Individual prediction**

> Events one by one varudhu. Current ID, adhukku munnadi irukkura kadaisi moonu events-la already irundhaa, alert raise pannanum. Current event-ai count panna koodaadhu. Start-la evlo earlier events irukko, avlo dhaan check panreenga. Oru event alert raise panninaalum, adhu count-la irukkum.
>
> Proposed AI solution enna pannudhu-na, idhuvaraikkum paatha ellaa IDs-aiyum oru set-la store pannudhu. Current ID set-la irundhaa alert. Sequence `A, B, C, D, A, D`. First one minute silent-ah yosichu rendu lists ezhudhunga. Proposal endha positions-la alert pannum? Actual rule endha positions-la alert pannanum?

**31:00–34:00 · Trace with your partner**

> Ippo unga partner-oda compare pannunga. Tracer, ovvoru event-ku appuram set-la enna irukku-nu sollunga. Checker, current event-ku munnadi irukkura moonu positions-ai point panni IDs-ai read pannunga. Rendu versions-oda alert positions-ai separate-ah note pannunga.

*Walk the room. If a pair gets stuck, ask them to cover the current and future cells and point to the three previous cells.*

**34:00–36:00 · Commit to the prediction**

> Rendu answers first endha position-la differ aagudhu-nu circle pannunga. Partner different answer sonnaa, avanga endha positions count panninaanga-nu kelunga. Rendu lists-aiyum vechukkonga. Kadaisila check pannuvom.

*Take a volunteered prediction if useful. Hold the verdict and advance at 36:00.*

## Slide 9 — Find a failing test and sketch a fix · 36:00–42:00

**36:00–38:00 · Find a shorter failing input**

> Ippo roles swap pannunga. Proposal wrong alert kudukkura oru shorter input kandupidikka mudiyumaa? Input-um rendu outputs-um ezhudhunga. Start panna kashtamaa irundhaa, six-event example-la irundhu oru event-ai remove panni, difference innum irukkaa-nu paarunga.

**38:00–40:00 · Sketch a repair**

> Oru event vandha udane computer follow panna mudiyura maadhiri unga fix-ai ezhudhunga. Adutha event varradhukku munnadi enna information store panneenga? Pudhu event vandhaa enna check pannuveenga? Store pannina information-ai eppo update pannuveenga?

*If needed, ask: “Set ungalukku enna sollum? Oru ID last-ah eppo vandhuchu-nu therinjikka, enna additional information venum?” For fast finishers, ask how to keep memory limited to three events.*

**40:00–41:00 · Test the boundary**

> Ippo repeat ID exactly three positions munnadi irukku-nu vechuppom. Rule-padi alert varanuma? Idhai check panna oru small input ezhudhunga. Correct output enna-nu pakkathula note pannunga.

**41:00–42:00 · Hear one team**

> Oru pair unga failing input-ai share pannuveengalaa? Proposal enna answer kudukkum, rule-padi enna answer varanum-nu sollunga. Mathavanga, andha gap-ai unga paper-la count panni paarunga.

*If nobody volunteers, invite the nearest pair to share one prediction. Advance to slide 10 at 42:00.*

## Slide 10 — Only event 6 should alert · 42:00–45:00

**42:00–43:00 · Reveal both outputs**

> Proposal positions five and six-la alert pannum. Actual rule-padi position six-la mattum alert varanum. Position five-la A irukku. Adhukku munnadi moonu events B, C, D. Earlier A position one-la irukku. Four positions back, so window-ku veliya. Alert illai.
>
> Position six-la D irukku. Previous three events C, D, A. Earlier D position four-la irukku. Two positions back, so alert varanum.

**43:00–44:00 · Explain the repair and boundary**

> Ovvoru ID-oda last position-ai oru hash map-la store pannalaam. Pudhu event vandhaa, mudhalla previous position irukkaa-nu lookup pannunga. Irundhaa current position-lendhu previous position-ai subtract pannunga. Distance three illa adha vida kammi-na alert pannunga. Alert vandhaalum varaavittaalum, kadaisila current position-ai save pannunga.
>
> `A, B, C, D, A`-ku alert illai. `A, B, C, A`-ku position four-la alert varanum. Gap exactly three, so adhu count aagum. Code-la `<= 3` check dhaan.

**44:00–45:00 · Close the session**

> Innaikku neenga rule-ai clear-ah padicheenga. Rendu approaches disagree aagura oru test-ai kandupidicheenga. Adhai vechu program enna remember pannanum-nu decide panneenga. Indha reasoning-ai interview-layum unga project code review-layum use pannalaam.
>
> Unga first EY Club meetup-ku oru small challenge. AI kudutha oru solution-ai choose pannunga. Adhai question panna vecha oru test case-ai eduthuttu vaanga. Enna maathineenga, yen maathineenga-nu unga group-kitta explain pannunga. Thank you, everyone. EY Club start panra students ellarukkum marubadiyum congratulations!

### Reference code for questions after the reveal

```python
def duplicate_alerts(events):
    last_seen = {}
    alerts = []

    for position, event_id in enumerate(events, start=1):
        previous = last_seen.get(event_id)
        if previous is not None and position - previous <= 3:
            alerts.append(position)
        last_seen[event_id] = position

    return alerts
```

> Complexity pathi kettaa, hash map approach expected `O(n)` time and `O(u)` extra space. `u`-na number of unique IDs. Window size always three-na, last three events-ai mattum vechu ovvoru muraiyum check pannalaam. Adhuvum `O(n)` time, constant extra space. Window size perusaa configurable-ah irundhaa, queue plus frequency map consider pannalaam. Window-la ore ID rendu murai irundhaa, oru copy veliya pona udane andha ID-ai map-lendhu delete panna koodaadhu. Adhanaala count thevai.
