# Bits, Bots and Brains

**Bala Hari M · EY Club opening · SNS College of Technology**

The clock starts when you begin speaking. The first 30 minutes include brief audience questions and a board trace. The final 15 minutes give students 12 minutes to work and 3 minutes to see the reveal. Cues in italics are stage directions. Read the quoted text aloud or use it in rehearsal.

Before the session, open the deck in Presenter View and keep a timer where you can see it. Put a marker and board nearby if available. Students can work on paper or in their phone notes. Put slide 8 on screen at **30:00**, slide 9 at **36:00**, and slide 10 at **42:00**.

## Slide 1 — AI gave you working code. Would you ship it? · 00:00–03:00

> Good morning, everyone. Thank you to the Department of Computer Science and Engineering, the faculty, and the student team for inviting me to the opening of the EY Club. Congratulations to the students who put this together. I’m Bala Hari. I work as a GenAI Consultant at Thoughtworks.
>
> I want to start with a situation many of you will recognise. You ask an AI tool to write a function. It gives you clean-looking code and a confident explanation. You try the sample, and it passes. A friend asks, “Can we ship it?” What would make you comfortable saying yes?

*At about 00:50, ask for hands and leave a few seconds after each question.*

> Who has used AI to write code for a project or coding problem? Keep your hand up if the generated code passed one test and failed later.
>
> Can someone give me the ten-second version? What did the sample miss?

*Take one or two answers. If the room is quiet, use this example.*

> Imagine a register button. The first click works. On a slow connection the student clicks again, and the system creates two registrations. A successful click tells you something. The repeated click tells you whether you handled the behaviour students will actually produce.
>
> Today we’ll use a small coding problem to practise that kind of thinking. Then you’ll be the reviewers. I’ll give you a proposed solution and ask you to find the first input where it fails.

*At 03:00, advance.*

## Slide 2 — What would make you trust the code? · 03:00–07:00

> When I review a solution, I first ask, “What should happen for this input?” Suppose the club takes event registrations. A student presses Register twice. How many records should exist for that student and event? Most of us would say one. Once we agree on one, we have a rule we can test.
>
> Next, I ask what the program has to remember. To spot that repeat, it may need to know which student registered for which event. If the program remembers only the student, it might stop that student from registering for a different event. If it remembers only the event, the second student might be blocked. The rule tells you which information belongs together.
>
> Finally, I look for a test where two plausible implementations produce different results. A single first-time registration may pass under either implementation. The useful test is the one that makes them disagree.

*At about 05:00, ask the room for two tests. Give 20–30 seconds of thinking time, then ask a student to state both the input and expected outcome.*

> Try this with your neighbour. What should happen if the same student registers for two different events? What should happen if two different students register for the same event? Assume places are available. What would you expect the system to return in each case?

*Debrief briefly. Both registrations can succeed in each example. If the room raises the last-seat case, acknowledge it and keep this example scoped to available seats.*

*From 06:00 to 06:35, write `student ID` and `event ID` side by side. Ask a student to pick the fields they would use as the key.*

> I’d use the pair of IDs together. The same student and a new event produce a different key. A different student and the same event also produce a different key. A repeated registration has both IDs in common. Each of your test cases tells us something about whether we picked the right key.

> This is where data structures enter the conversation. Once we can describe what the program needs to know and what question it must answer, we can decide how to store that information. Let’s try that on Two Sum.

## Slide 3 — Two Sum starts with a precise rule · 07:00–12:00

> Here are four values: two, seven, eleven, and fifteen. Our target is nine. Choose two different positions whose values add up to nine. Today I’m numbering positions from one because we’re reading the slide together. Take twenty seconds and write the exact answer the function should return.

*Pause for 20 seconds. Ask for the values first and the actual output second.*

> Two and seven add up to nine. The return value is positions one and two. If I say “two and seven” in an interview, I’ve found the right values, but I still need to answer the question about positions. Getting that distinction out of the way early saves time when we start coding.
>
> Now let’s test the word “distinct.” Imagine the input is a single three and the target is six. Three plus three is six. Can we return the same position twice?

*Pause for responses. Write `[3]` and `[3, 3]` on the board or say both inputs slowly.*

> With one three, we have one position. With two threes, we have positions one and two, and those form a valid pair. Matching values are allowed as long as the positions are different.
>
> In this first example there’s one valid pair. Before writing a function someone else will use, I’d also agree what to return if no pair exists, or if more than one exists. For the tests we’ll use later, we can return `None` when there’s no pair.

*At about 10:45, ask the room to restate the contract in one sentence. Accept a student answer, add any missing word, and transition.*

*If you reach this point early, ask students to translate the answer to zero-based indexing, then to tell you what changes if the list has more than one valid pair. Give them 30 seconds before you call on anyone.*

> With zero-based indices, the same pair is zero and one. When several pairs work, the function still needs two distinct positions. If a caller needs the first pair in a particular order, that’s an extra requirement. We would write it into the contract before choosing the algorithm.

> We know what the output means. Let’s find the simplest method we could explain to someone who can’t already see the answer.

## Slide 4 — Start by checking pairs · 12:00–17:00

> I’ll keep the same four values and change the target to twenty-six. Start with two. Pair it with seven, then eleven, then fifteen. None of those works. Move to seven. Pair it with eleven and then fifteen. We still haven’t found it. Finally, pair eleven with fifteen. That gives us twenty-six.

*At about 12:45, draw or dictate the checks: `(2,7)`, `(2,11)`, `(2,15)`, `(7,11)`, `(7,15)`, `(11,15)`. Ask students to count the checks and predict where the inner loop should start.*

> There are three checks for the first value, two for the second, and one for the third. Starting the inner loop one place to the right of the current position gives us two guarantees. We use distinct positions and we visit each unordered pair once.
>
> For four values, that’s six candidate pairs. For `n` values the worst-case count is `n(n−1)/2`. That’s why we describe the time as `O(n²)`, or quadratic. If we return as soon as we find a pair, we only need a few loop variables besides the input. The extra space is constant.

*At about 15:00, ask what happens when the match comes first and what happens when no pair exists. Give the room 20 seconds and take two brief replies.*

> A match at the start can finish quickly. In the worst case the match is last or absent. Both cases help you explain what your complexity claim actually means.
>
> Suppose I take the input from a hundred values to two hundred. Do we do about twice as many pair checks or about four times as many? Use the count we just derived. A hundred values give 4,950 pairs. Two hundred give 19,900. That’s about four times the work. Now we have a concrete reason to look for repeated work in the scan.
>
> Keep this simple solution around as a reference. For a few small inputs, I can compare a faster algorithm with the pair scan. If the contract allows several pairs, I check that its answer is valid instead of demanding the very same pair.

## Slide 5 — A hash map remembers earlier positions · 17:00–23:00

> Back to target nine. The pair scan asks, “Which other value should I try next?” There’s a more direct question. If the current value is seven, exactly which number do I need? Nine minus seven gives me two.
>
> Start at position one. The value is two, so we look for seven in the map. The map is empty. Store an entry that says, “I saw value two at position one.” Now move to position two. The value is seven. We need two, and there it is in the map, with position one attached. We can return positions one and two immediately.

*At about 18:40, point to each part of the trace. Ask why the map stores a position rather than a Boolean.*

> A set could tell us that two appeared. The map also tells us where it appeared, which is what the return value needs.
>
> Let’s revisit our single three. If I store the current three before looking for its complement, the lookup may find the current position. That’s a mistake. When we look first, every position in the map is earlier than the one we’re processing. With `[3, 3]`, the first three goes into the map and the second can correctly find it.

*At about 20:00, ask someone to trace `[3, 3]`, target 6, with an empty map. Have them show the state after the first and second reads. If CS Visually is already ready, you can use up to 90 seconds of this block for the same trace.*

*If you’re using the board instead, write `[8, 1, 6, 3, 4]` with target 10. Give everyone 40 seconds to find the first successful lookup. Ask a volunteer to fill in the map up to that point.*

> Eight needs two. One needs nine. Six needs four. Three needs seven. Those lookups miss, so we remember each value and its position. When four arrives, it needs six. Six is already at position three, so we can return positions three and five. Notice what information we never had to search for again. Every earlier value we might need was already available in the map.

> Here’s the trade-off. A hash map lets us look up the needed value in expected constant time. One pass gives expected `O(n)` time. We can store up to `n` different values, so we use `O(n)` extra space.
>
> If the input were tiny or memory were tight, there could still be a case for the simple scan. In an interview or a code review, I want you to be able to say what you gained and what it cost you. Now suppose AI writes this map-based code for you. How would you check it?

## Slide 6 — A passing sample is one data point · 23:00–28:00

> We’ve already seen the ordinary example. Here are two more: `[3, 3]` and `[3]`, both with target six. For the one-element input, our contract says to return `None`. Take a minute and decide what mistake each test might catch.

*Give 45–60 seconds. Ask for the expected output before discussing the implementation. If an answer is vague, ask which line or assumption the test challenges.*

> `[3, 3]` should return positions one and two. If the code drops repeated values before doing the search, it can lose a real answer. `[3]` should return `None`. If the code inserts before lookup, it may match the position with itself.
>
> Think about how you’d check any returned pair. Are the positions actually within the input? Are they different? Do the values at those positions add up to the target? These checks are cheap to write and easy for another engineer to understand.
>
> Here’s a prompt I find more useful than asking for an implementation alone: “Tell me what the program remembers after each iteration. Show me two inputs where a plausible wrong implementation would return a different result.” Then work out those expected results yourself and compare.

*At about 25:30, give students a minute to invent one more test. Ask them to predict the output and name a mistake it would catch. Take two examples.*

> One useful test is `[1, 2]` at target ten. Two positions exist, but their values never add up to ten. The code must search all the way through and return `None`. Another is `[0, 0]` at target zero. That should return both positions. If a check treats zero as missing, this is how you’d notice.

*At about 27:20, finish any responses and move into the transition.*

> We’ve seen the workflow with a familiar example. In the exercise, the question changes. Your job is to decide whether the proposed code remembers enough to follow the rule.

## Slide 7 — Your turn to review a proposed solution · 28:00–30:00

> Turn to the person next to you. One of you will trace what the proposed solution does. The other will check what the rule asks for. If you’re in a group of three, ask the third person to keep time and capture both answers. You can do it on paper or in your phone notes.
>
> You’ll get six minutes to trace the example. Then you’ll have six minutes to find a failing test, sketch a repair, and check a boundary case. We’ll use the last three minutes to reveal the answer together. A few clear lines of pseudocode are enough.
>
> At the end I’ll ask one pair to share a test. When you explain it, give the input, the output the proposal would produce, and the output the rule requires.

*Let pairs form. Set a timer. Advance at 30:00.*

## Slide 8 — Activity: Predict the duplicate alerts · 30:00–36:00

**30:00–31:00 · Predict on your own**

> Events arrive one at a time. Raise an alert when the same ID appears among the previous three events. The current event isn’t in its own window. At the beginning, look at however many earlier events exist. Every event counts, even if it raised an alert.
>
> The proposed solution keeps a set of every ID it has ever seen and alerts whenever the current ID is already in that set. Look at `A, B, C, D, A, D`. Write down which positions the proposal alerts on and which positions the actual rule should alert on. Work silently for the first minute.

**31:00–34:00 · Trace in pairs**

> Compare your two lists. One person should track what’s in the proposal’s set after each event. The checker should point to the previous three positions and read their IDs aloud. Write the alert positions for each version separately.

*Walk the room. If someone gets stuck, ask them to cover the current and future cells, then point to the earlier cells their rule can look at.*

**34:00–36:00 · Commit to an answer**

> Circle the first position where you think the answers disagree. If your neighbour has a different answer, ask which earlier positions they counted. Keep both lists handy. We’ll check them together at the end.

*Take one volunteered prediction if useful. Ask for reasoning and hold the verdict. Advance at 36:00.*

## Slide 9 — Activity: Find a failing test and sketch a fix · 36:00–42:00

**36:00–38:00 · Find a short failing input**

> Swap roles. Find a shorter input where the proposal raises the wrong alert. Write the input and both outputs. If you’re stuck, try removing one event from our six-event example and check whether the disagreement still happens.

**38:00–40:00 · Sketch a repair**

> Write a rule the computer could follow one event at a time. What will you store before the next event arrives? What will you check when an event arrives, and when will you update what you stored? Pseudocode is fine.

*If a pair needs a hint, ask, “What can the set tell you about an ID? What would it need to tell you about its most recent appearance?” For fast finishers, ask how to keep memory limited to the last three events.*

**40:00–41:00 · Try the boundary**

> Take an ID that appeared exactly three positions earlier. Under the rule, should it raise an alert? Write down a small input that would check this.

**41:00–42:00 · Hear one team**

> Can one pair read out their shortest failing input and tell us where the proposal and expected output disagree? Everyone else, check the gap on your own page as you listen.

*At 42:00, advance to slide 10. If no one volunteers, ask the nearest pair to give their expected alert positions and use that to start the reveal.*

## Slide 10 — Reveal: Only event 6 should alert · 42:00–45:00

**42:00–43:00 · Compare the traces**

> The proposed set alerts at five and six. The actual rule alerts only at six. Let’s see why. At position five, the ID is A. The previous three events are B, C, and D. The earlier A is at position one, four positions back, so there’s no alert. At position six, the ID is D. The previous three events are C, D, and A. D appeared at position four, two positions back, so we alert.

**43:00–44:00 · Explain the fix and boundary**

> A hash map can remember the last position of each ID. For each new event, first look up its previous position. If it exists and the distance is at most three, raise an alert. Then save the current position, whether you raised an alert or not. The latest previous appearance is enough because every older appearance is farther away.
>
> `A, B, C, D, A` should produce no alert. `A, B, C, A` should alert at position four. The distance there is exactly three, so it counts. In code, that’s a less-than-or-equal-to check.

**44:00–45:00 · Close the session**

> You used the same reasoning on a new problem. You defined what the system should do, found a case where two approaches disagreed, and worked out what the code needed to remember.
>
> For your first EY Club meetup, bring a test case that made you question an AI-generated solution. Show what you changed and why. That’s a conversation you can have in an interview, in a project review, or with the person sitting next to you. Thank you, and congratulations again on opening the club.

### Reference code for after the reveal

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

The map uses expected `O(n)` time and `O(u)` extra space for `u` unique IDs. For the fixed three-event rule, scanning only the last three IDs also takes `O(n)` time and needs constant extra space. If asked how to extend this to a larger configurable window, suggest a queue and a frequency map. The count prevents removing an ID from the map while another copy is still inside the window.
