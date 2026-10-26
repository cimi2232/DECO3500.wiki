**Poster and promotional material:** [A2 poster](https://github.com/cimi2232/DECO3500/blob/main/Documentation/a2-poster.png) and the [On The Beat trailer](https://github.com/cimi2232/DECO3500#on-the-beat), which is embedded at the top of the repository README.

**Prototype:** https://on-the-beat.fly.dev, open on two phones. No account or password is needed. Step-by-step instructions are in the [repository README](https://github.com/cimi2232/DECO3500#try-the-prototype), and the code is in [`Prototype/`](https://github.com/cimi2232/DECO3500/tree/main/Prototype).

## Summary

Our domain is live music, and in particular the wait between arriving at a venue and the main act. People told us they would like to talk to the fans around them but almost never do, because they cannot tell who is open to it and starting is awkward on your own. One participant sat beside a fan of the same artist for a whole show, meaning to say something, and lost them in the dark at the end. Our design opportunity was: how might we help solo concert-goers start low-pressure, voluntary connections through short, artist-themed activities before the show? On The Beat is a phone app for one night at one venue, with an optional wristband, where you arm a card such as SAY HI or FIRST SONG?, and only when two people both say yes does either of them learn the other's first name and a quiet spot to meet.

## Process

### Research

We ran two rounds of semi-structured interviews about going to gigs, with four to six participants in each round, and coded them into themes (the transcripts and analyses are in this repository). The first round kept returning to long waits, losing people in crowds, shared taste in an artist as the easiest way into a conversation, and wanting control over when you are approached. Solo fans wanted to meet others but feared interrupting, and judged who was approachable from smiles and eye contact. The second round added that energy and privacy vary across a night, so joining has to stay optional, and that a device should be useful and light enough to forget about.

![The research half of our A2 poster](https://github.com/cimi2232/DECO3500/raw/main/Prototype/docs/images/poster-research.png)

*The research half of our A2 poster: the context, our design opportunity and what the interviews told us.*

![Affinity maps of two interviews](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Design/01-affinity-map.png)

*Our affinity map board on Miro: the problem statement, the two themes we grouped findings into (social connection and navigation, with On The Beat where they overlap), and the affinity maps of two interviews. Participants' names are blacked out.*

![Second-round interview analysis](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Design/03-experience-requirements.png)

*The second-round interviews (n=4): quotes coded into themes, and the themes turned into three experience requirements.*

### From Crew Pact to On The Beat

Our first direction, Crew Pact, let a group of friends agree a plan before the night that worked with no signal. A participant who tried it in early September told us a plan made before anyone has seen the venue would not survive the night, and that they would skip pre-show missions to save energy. Neither of our concepts helped with the fan they never spoke to, because both were about people who already knew each other. We turned to strangers, with a wearable and a companion app built around social games.

![Our first concept, a shared pre-show planner](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Design/02-first-concept.png)

*Our first concept from the proposal: a shared pre-show planner for a group of friends.*

![Two screens of the Crew Pact prototype](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Design/06-crew-pact-prototype.png)

*Crew Pact, the working prototype a participant tried in early September: joining a crew, with what joining lets the others see, and the pact board, where friends fit what they want to do between doors and the support act. The show and the crew are sample data.*

From a team Figma prototype with three activity cards we kept one idea: arming a card replaces app content with an instruction about the room, so the phone goes back in the pocket. We wrote a design brief for a dark, loud room, one hand and people who feel self-conscious, with a safety model of four promises: nobody sees where you are, no name and no photo until you both say yes, one tap makes you invisible, and if someone declines you never see each other again that night.

![The Figma prototype for testing round 1](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Design/04-week8-figma-prototype.png)

*The team's Figma prototype for testing round 1, with its three activity cards: SAY HI, FIRST SONG? and LET'S DANCE!*

### Design revisions

The design went through six revisions on 22 and 23 September, each checked screen by screen against the brief. Most problems were places where the design said one thing and did another, such as a match screen showing a song the person had never picked. Revision 6 added a real wristband (an M5StickC Plus), since the SAY HI card already told people to look for blue wristbands, but a phone without one stays a complete way to use the app.

![A wristband showing MEET 45](https://github.com/cimi2232/DECO3500/raw/main/Prototype/docs/images/wristband-meet.png)

*A wristband during a meeting, its screen captured from a real band.*

![Two phones in the same meeting](https://github.com/cimi2232/DECO3500/raw/main/Prototype/docs/images/meeting-same-number.png)

*Two phones in the same meeting show the same number and the same spot to meet.*

### Building and testing

The working build started on 24 September, with more than a thousand automated tests, alongside two rounds of user testing and an end-to-end test:

- In testing round 1 (Week 8) participants tried a simple find-a-friend app with coloured wristbands. Dancing straight away felt too sudden and awkward, people needed clearer instructions and a smoother way into talking, a wristband had to signal openness without labelling anyone as alone, and small, portable rewards were preferred. The protocol and key findings are in [Documentation/Evaluation](https://github.com/cimi2232/DECO3500/tree/main/Documentation/Evaluation). So the flow became match, talk, then play: SAY HI and a conversation prompt first, then a choice of music activities. We looked at guessing a song from a short clip, taking turns on lyrics, recreating a short video trend and posing for a photo together, and at making the dance easier with simpler moves, a choice of difficulty and time to practise.
- On 12 and 13 October we ran an end-to-end test with four users. It found fifteen problems, such as a blocked person's phone still showing the match, and all were fixed on 13 October.
- Testing round 2 (Week 11) was a contextual inquiry at the Zara Larsson concert at Riverstage on 14 October, a pilot and then the concert itself, using the team's v3 flow. Fans tried it in pairs: SAY HI with the wristband's colour and a conversation prompt, then song guessing, dancing or artist trivia, then finishing and giving feedback. They found it fun, spontaneous and helpful for breaking the ice, and the fabric wearable comfortable. But some activities felt individual rather than cooperative, dancing could still feel awkward, people asked for more mini-games such as tic-tac-toe, and some did not realise they could choose or skip an activity. We took three things from it: shorter onboarding, clearer ways to choose, skip and switch activities, and more cooperative games. It also showed us that enjoying an activity together is not the same as making a connection. Its interview guide is in the same folder. Unpairing from the wristband and a poster screen for the venue's wall were built the next day.
- On 19 October we let a meeting grow to four people, as long as everyone already in it says yes to the newcomer, and removed every show and quiz fact we had made up for testing.

![Matching coloured wristbands in testing round 1](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Evaluation/round1-wristbands.jpg)

*Testing round 1: matching coloured wristbands. Photos from testing are cropped or blurred so no one can be recognised.*

![Trying the dance challenge in testing round 1](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Evaluation/round1-dance.jpg)

*Testing round 1: trying the dance challenge.*

![A fan wearing the wristband in testing round 2](https://github.com/cimi2232/DECO3500/raw/main/Documentation/Evaluation/round2-wristband.jpg)

*Testing round 2 at Riverstage: a fan in the queue wearing the wristband.*

![The home screen and SAY HI armed](https://github.com/cimi2232/DECO3500/raw/main/Prototype/docs/images/home-and-say-hi.png)

*The home screen, where you swipe between the cards, and SAY HI once it is armed: the screen turns blue, which means hello.*

### What the exhibition changed

At the Week 12 trade show we wrote down six pieces of feedback and fixed two the next day. A blinking number was a weak clue in a loud room, so people in a meeting can now send short notes such as "I'm by the stage", and HOLD IT UP shows the number full screen above a crowd. There were too many steps before anything happened, so the first name moved onto the promises page, returning visitors skip the start screen, and the wristband practice has a clear SKIP PRACTICE button.

![Notes between the people in a meeting](https://github.com/cimi2232/DECO3500/raw/main/Prototype/docs/images/meeting-notes.png)

*Added after the trade show: short notes between the people in a meeting, and HOLD IT UP to show the number full screen.*

### Limitations

One server holds about a hundred active people at a venue. The wristband's "who is near" feature has only been tried with a handful of bands, it has no vibration motor for a loud venue, and its battery is short. No real venue staff have used the staff page. The full list is in [What is not done](https://github.com/cimi2232/DECO3500/blob/main/Prototype/docs/not-done.md).

### Relevant theory

Olsson et al. (2020) review technologies that support social interaction between people in the same place, and group their purposes as encouraging interaction, increasing awareness of others, breaking the ice, revealing common ground and engaging people in collective activity. They were the social objectives for both rounds of testing. After round 2 we focused on collective activity, which is why the cards became things people do together.

Schmidt (2002) argues that awareness in cooperative work is something people actively do, by monitoring each other and making their own activity visible, and not a state that a system hands them. So the app helps people show that they are open to talking, through a coloured card and wristband, and leaves the noticing to them.

Buruk et al. (2019) set out a design framework for playful wearables, including wearables that show something about the wearer to the people nearby and so give them a reason to talk. It shaped our move to a wristband that carries the signal while the phone stays in the pocket.

## Who did what

- **Cimi:** took part in the early discussions about the concept and its direction, created the low-fi prototype with Junaid, worked on the poster with Junaid and Dawn, planned testing round 2 at the Zara Larsson concert and wrote its interview questions with Dawn, wrote up what both testing rounds found, and filled in our Digital Ethics Canvas with Dawn.
- **Dawn:** analysed the first-round interviews and built the affinity map, researched the theory above, developed the concept and the early app UI, built the app for testing round 1, worked on testing round 2 and the ethics canvas with Cimi, worked on the poster with Cimi and Junaid, and prepared the trade show.
- **Junaid:** conducted interviews and the thematic analysis of the second-round interviews,
identifying key social and privacy needs, contributed to concept discussions, presented the
domain section, and helped write the poster's context and research insights.
- **Marvin:** led problem framing, stakeholder mapping, the How Might We questions, competitor analysis, the scoping canvas and solution sketches, contributed with the v3 app prototype, user testing and analysis, and helped design the project pitches.
- **Lewis (Ziming):** interviewed three participants, built Crew Pact and tested it with a participant, built the working prototype from the team's Figma design (the phone app, the relay server and the wristband firmware, with more than a thousand automated tests), chose and listed the wristband hardware, proposed four more activity cards, ran the four-user end-to-end test and fixed what it and the trade show feedback found, made the trailer, supplied the poster's final screenshots, and wrote up the repository README and these wiki pages.

Each of us interviewed at least one participant.

## References

Buruk, O. "Oz", Isbister, K., & Tanenbaum, T. J. (2019). A design framework for playful wearables. In *Proceedings of the 14th International Conference on the Foundations of Digital Games* (pp. 1–12). ACM. https://doi.org/10.1145/3337722.3337733

Olsson, T., Jarusriboonchai, P., Woźniak, P., Paasovaara, S., Väänänen, K., & Lucero, A. (2020). Technologies for enhancing collocated social interaction: Review of design solutions and approaches. *Computer Supported Cooperative Work (CSCW), 29*(1–2), 29–83. https://doi.org/10.1007/s10606-019-09345-0

Schmidt, K. (2002). The problem with "awareness": Introductory remarks on "Awareness in CSCW". *Computer Supported Cooperative Work (CSCW), 11*(3–4), 285–298. https://doi.org/10.1023/A:1021272909573
