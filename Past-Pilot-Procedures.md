Actually, thanks to HQ's suggestion we can simplify the pilot to the following:

Just see how well each learner can perform on Josh's user-study rubric after using only CDT.

Then compare with Josh's user-study scores from Isopleth.

Recruiting message on social media chats:

"Hi [name], I'm running a pilot study on Javascript developers of varying experience levels for my PhD research. I was wondering if you have any experience with Javascript?"
If reply:
"In that case, can you be a participant in my study? Are you free anytime [timing] for around half an hour? I can come to you on campus."
Debrief for ethics purposes:

"feeling stupid effect":
“Keep in mind that we’re testing the computer system. We’re not testing you.”
“The system is likely to have problems in it that make it hard to use. We need your help to find those problems.”
“Your test results will be completely confidential.”
“You can stop the test and leave at any time.”
professionalism
Time, Comfort, Informed Consent, Privacy, Control (they can stop)
Tell them how they helped. Posthoc explanation.
Prod the user to think aloud. "Could you say more about what you're thinking here?"
If they're really stuck forever, note the obstacle and then help them get to the next step
Keep in mind that once you explain something, you lose the chance to find out what the user would have done by themselves.
critical incidents, which are moments that strongly affect usability, either in task performance (efficiency or error rate) or in the user’s satisfaction
can use recording to pinpoint to critical incidents immediately after test (in a debrief), and get more info on critical incident
I) Classify learner as junior (< 1y experience) or senior (> 3y experience)

II) Time split:

5m using feature
5m drawing how feature works: from responding to a user interaction TO creating a visual effect on the webpage
5m show how to use CDT (see III)
25m to use CDT and they can stop whenever they are confident about how the feature was implemented => as they use CDT, update Pilot Data / obstacles, note times in video => as they use CDT, find out what their hypotheses are when using features
10m to describe new understanding => extend pre-test diagram (diff ink color for post test) => pseudocode to describe program flow from start to end of interaction => diagram of conceptual model => see (step IV) questions
III) Tell them (ahead of time) in CDT they can:

use source code files
use inspect element
view images
make breakpoints and step through
hover over elements in html view in inspect elements
IV) Post-test questions:

difference between pre and post test
features of CDT that helped
programming concepts / design patterns learned
features in CDT they want
Appendix notes:

No one was arguing that isopleth is for line-by-line. Isopleth is good for components/relationships(async)/data-flow (josh's).
Histography / harder. Recruit novices.
Can answer questions on how to use CDT
Make sure pilot is as close to isopleth study as possible

===

Pilot Procedure:

For each learner, record their demographic data by collecting their linkedin and classifying them as Junior, Junior (advanced), Senior.
Use quicktime player screencast recording with audio and turn it on.
Present the learner the following 2 sites:
XKCD 1110 and ask them how it works
Histography and ask them how hovering over the dot produces the historical event bubble
Ask them what they think is going on each step of the way. Ask them to draw diagrams and write pseudocode to describe what's going on as detailed as possible in the following stages (yes this is not as concrete as Scott Klemmer's recommendation of using mcq's which we should do for an actual study):
initially after just using the feature (10 min cap per site though they can stop early if they want)
after looking at source code files (25 min cap per site though they can stop early if they want)
after using Isopleth (25 min cap per site though they can stop early if they want)
after playing the following game [description will be adjusted for XKCD in the XKCD case] (25 min cap though they can stop early if they want):
“Play with histography.io and pick a feature you like, such as “mouseover a dot and wait to let it’s associated event appear”. You’re going to reload the page and enact just that feature. But before you do that scan the source code and just guess where the feature is implemented. Put a break point at all points in the code where you think the feature "runs through". Run the feature (i.e. mouseover to trigger a historical event bubble). If you get a breakpoint hit, good job! Step through the code. Note the variable values and functions called. Understand how the code makes the feature ‘happen’. If you don’t get a hit, try a different break point.”
Synthesize the data by scoring each learner for each of the 4 stages above using Josh's user-study rubric. Also report the amount of time during each stage.
Report whether the Isopleth learning delta is substantial.
Reference "Study" (really Pilot) Design section of RRC: https://docs.google.com/spreadsheets/d/15UQq6uwkNPhDJyiqGvreHCU5QxeIsKhBmhmmp4vo9h0/edit#gid=1462684753