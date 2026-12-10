# SidelineReel: Product Manager Assessment

**Video:** https://www.loom.com/share/825271d5fc2d462bb471f9c274b04097
**Prototype (live):** https://overlord-m.github.io/sidelinereel/
**Prototype source:** https://github.com/overlord-m/sidelinereel (single `index.html`, opens offline too)
**Candidate:** Anudeep Maity · [Resume](https://drive.google.com/file/d/17-7sdM0Jq_fzdj6u51rVt3Tus7MhcMMO/view) · [Portfolio](https://anudeepmaity.in)

Prepared for [Ajaia](https://ajaia.ai) as the SidelineReel PM assessment.

---

## Task 1. The roadmap call

### What the five materials say when read together

| # | Material | What it says on its face | What it says next to the others |
|---|---|---|---|
| 1 | Carla Reyes (Ridgeline) email | Livestreaming or Ridgeline may leave | Her own words: the **highlight reels** are why half her parents renewed. The thing keeping Ridgeline is the reel, so the reel has to be right. |
| 2 | Research summary | Parents want more editing (58% of 210) | 6% of parents opened the Reel Editor in 90 days and under 1% of those finished an edit, so well under 0.1% of parents complete one. The Share button on the auto-recap is used in 90% of recaps. Parents share what we make for them and rarely edit it. |
| 3 | Support tickets | Five unrelated complaints | Three of five are the same bug at three different clubs, **one of them Ridgeline**: wrong player in the reel when jersey numbers look alike (14 vs 4, 1 vs 11, swapped digits). Icon and watermark are minor. |
| 4 | Sales Slack | Commit to some version of livestreaming | $180k account, highest-risk renewal. Sales needs something concrete to say. Nothing here says livestreaming is the only concrete thing. |
| 5 | Product Health: Reel Share Rate 92% | Reels are working | It counts only opened reels. About 30% of generated reels are never opened, so the share rate over all generated reels is about **64%** (0.92 x 0.70). The analytics team names two causes for unopened reels: late-night notifications and **wrong-player thumbnails on similar jersey numbers**. |

The wrong-player tagging error shows up in three separate materials (tickets, the analytics note, and indirectly in Carla's own club). It is the one problem that damages the product's core job, which is putting the right player's moments in front of that player's family.

### Ranking

| Rank | Build | Evidence | Size |
|---|---|---|---|
| **1** | **Roster tagging confidence check for look-alike jersey numbers.** When the model is unsure, or two roster numbers are easy to confuse (1/11, 4/14, 12/21), the clip goes to the team's reviewer (usually the team manager) for a one-tap confirm before reels and the recap are built. If a wrong clip still reaches a family, the parent taps "Wrong player?", picks the right player from the roster photos, and the fix goes to the reviewer. | 3 of 5 tickets across 3 clubs incl. Ridgeline; analytics names wrong-player thumbnails as a cause of the ~30% unopened reels; Carla says reels drive her renewals | Medium |
| 2 | **Send reel notifications at a family-friendly local hour** (e.g. 7:30 pm in the club's time zone), not whenever processing finishes. | Analytics names late-night delivery as the other main cause of unopened reels | Small |
| 3 | **Fix the headline metric.** Report Share Rate over all generated reels (~64% today) alongside the opened-only number, and add "wrong-player reports per 1,000 clips". | Product Health excludes 30% of reels; we cannot see the problem we are fixing | Small, analytics only |
| **Next bet** | **Livestreaming, starting with discovery now and Ridgeline as the design partner.** The next big thing we pick up once #1 has shipped and the reel numbers are healthy. | Our biggest account ($180k a season) is asking, their board wants it, and grandparents and scouts are a real new audience | Large, scoped after discovery |
| Backlog | Watermark missing on camera-roll saves | One coach ticket, self-described as not urgent | Small bug |
| Backlog | All-sports app icon | One ticket, cosmetic | Small |

### Livestreaming: next, but not now

Ridgeline matters. It is our biggest club by a wide margin, $180k a season, and its board is telling us where it wants the product to go. Livestreaming is a promising direction: it reaches people the reels don't (grandparents who can't attend, college scouts) and it could make SidelineReel the place a club's whole season lives. It is the next big thing we pick up.

I wouldn't build it right now, though. We should fix what people already love the app for before we start the next big thing. Carla's own email says the highlight reels are why half her parents renewed. Those same reels are putting the wrong player's clip in front of families, including at Ridgeline this week. If we move the team to a large new product while the core one is mis-tagging players, we risk the reason Ridgeline renews in order to chase a reason it might. Livestreaming is also a different kind of product: real-time video infrastructure, cost per game, and consent and safeguarding for live footage of minors watched by people outside the club. That deserves proper discovery, and a six-week rush to hit a signup date won't allow for it.

So the order is: make the reels right (weeks 1 to 6, before Ridgeline signups), start livestreaming discovery alongside it with Ridgeline's board, then build livestreaming on a foundation families already trust.

### What I would NOT build next

More Reel Editor controls (the survey's top ask). What parents say and what they do point opposite ways: 58% ask for editing, 6% open the editor, under 1% of those finish. The 90% share rate on auto-recaps shows the value is in the reel arriving done. More controls would serve the fraction of a percent who edit today.

Livestreaming in the next six weeks. For the reasons above, it comes next, after the reel fix, and starts with discovery.

### What we tell Carla and Jamal (concrete, inside six weeks)

1. Honesty about timing. Livestreaming is on our roadmap as the next big bet, and we will not ship it before Ridgeline's signups. We say why: we are putting the next six weeks into making every Ridgeline reel show the right player, because the reels are what her parents renewed for.
2. A dated commitment on what we will ship: the jersey confirmation and the fix flow go live before Ridgeline signups open, with Ridgeline as the first club on them.
3. A seat at the table on livestreaming: Ridgeline becomes the design partner. We meet her board in the next two weeks to learn exactly who needs to watch live and why, and we bring back a scoped plan and a realistic timeline.
4. A number for her board: a before and after of wrong-player reports and of reels opened per family at Ridgeline, so she walks into the board meeting with evidence and a plan.

**Draft reply to Carla** (Jamal sends it, I join the call):

> Carla, thank you for being straight with us. Livestreaming is on our roadmap as the next big thing we build, and we'd like Ridgeline to shape it with us: can we meet your board in the next two weeks to hear who needs to watch live and why? What we won't do is rush it out before your signups. Your parents renewed for the highlight reels, and this week one of your families got another child's clip in their daughter's reel. Before signups, we are shipping a fix that has each team's manager or coach confirm look-alike jersey numbers and lets parents point to the right player, with Ridgeline first in line. You'll have a before-and-after on reel accuracy to bring to your board, together with our livestreaming plan.

### If someone pushes back

- **"We lose $180k if we say no."** We are saying yes to livestreaming, just after the next six weeks. Ridgeline renewed half its parents on reels, and the reels at Ridgeline are mis-tagging players right now. A livestreaming promise for signups would be a date we miss. A fix she can see, a design-partner seat and a scoped plan give her board something real to look at.
- **"Then why not build both at once?"** Livestreaming needs the same video and engineering people as the reel fix, and it brings new infrastructure and safeguarding work. Splitting the team would slow the fix that protects the renewal. Discovery for livestreaming can run in parallel because it needs Carla's board and research time, not engineers.
- **"58% of parents asked for editing. Aren't you ignoring users?"** In the same 90 days fewer than 1 in 1,000 parents finished an edit while 90% of recaps got shared. I'd rather go by what parents actually do.
- **"Share rate is 92%, so the reels are fine."** That figure leaves out the 30% of reels nobody opens. Over all reels it is about 64%, and the analytics team ties part of that gap to the exact bug ranked first.
- What would change my mind on timing: if discovery shows a small version (for example, one camera, one field, club-only viewers) that reuses the existing sideline cameras without new safeguarding risk, it could start sooner, right after the reel fix ships.

---

## Task 2. Spec: Jersey number confirmation

### Problem
SidelineReel reads a jersey number from footage and matches it to the roster. When two roster numbers look alike (1 and 11, 4 and 14, 12 and 21), it sometimes puts one player's clip in another player's reel. Three clubs reported it this week. A wrong clip also becomes the reel thumbnail, which the analytics team links to reels that are never opened.

### Outcome
- Wrong-player clips reach families rarely, and when one does, the parent can point to the right player in a few taps and the clip moves to the right reel.
- Every confirmed answer becomes a labelled example, so the tagging model improves on exactly the numbers it confuses.
- Primary metric: wrong-player reports per 1,000 clips delivered. Target: down 80% within 4 weeks of launch at pilot clubs.
- Secondary: share of generated reels opened (today ~70%), and Share Rate over all generated reels (today ~64%).
- Guardrail: median clips per player per week does not drop more than 10% (accuracy should come from the reviewer's answers, so reels shouldn't shrink).

### Users
- Reviewer (team admin): the person on each team who confirms unsure clips. Usually the team manager, a parent volunteer who already runs the team's admin, because coaches are busy on game day. The coach can review too. Set per team at season setup; if nobody is set, the club admin is the reviewer. Has 2 minutes on a phone.
- Club admin: sees every team's queue, gets a reminder when a team's queue sits unchecked for 12 hours, and can review on the team's behalf.
- Parent: watches and shares the reel; suggests the right player when a clip is wrong.

### How it works
1. After footage is processed, each detected clip has a roster match and a confidence score (0 to 1) from the existing tagging model.
2. A clip is marked Needs check if either:
   - confidence is below 0.85 (configurable per sport), or
   - the detected number has a look-alike on the same roster. Look-alike pairs: one number is the other with a digit added or removed (1/11, 4/14, 7/17, 2/22), or the same two digits swapped (12/21, 34/43). The list is computed per roster when the roster is saved.
3. Clips marked Needs check are held out of personal reels, thumbnails and the auto-recap until resolved.
4. The reviewer gets one notification per game: "3 clips need a quick check before reels go out." The check screen shows the clip, a zoomed crop of the jersey, and the two most likely players by name and number. One tap assigns it. Other options: "Someone else on the roster" (pick from list) and "Not our player / no one".
5. When the queue is empty, or at the review deadline (24 hours after upload, or 2 hours before the scheduled recap, whichever comes first), reels are built. Clips still unresolved at the deadline are left out of reels.
6. Every clip in a parent's reel has a "Wrong player?" action. It opens the clip, a jersey close-up and the team's roster photos (the photos clubs already collect at registration), with look-alike numbers shown first. The parent picks the player they see, or "It's not [child's name], but I'm not sure who". The clip leaves their child's reel at once, and the suggestion goes to the reviewer's queue with the parent's pick highlighted.
7. The reviewer confirms or changes the suggestion in one tap. A confirmed clip moves to the right player's reel, and the parent sees the outcome.
8. Every reviewer answer, from the check queue or a parent fix, is saved as a labelled example (clip, jersey crop, model's read, confirmed player) for the tagging team. Look-alike pairs that keep producing fixes feed back into the Needs check rules for that club.

### In scope
- Needs check rules (confidence threshold + look-alike pairs) and holding those clips back
- Reviewer confirmation screen (mobile first), per-game notification to the team's reviewer, and a 12-hour reminder to the club admin
- Review deadline with leave-out fallback
- **"Wrong player?"** on parent reels: pick the right player from roster photos, instant removal from their child's reel, reviewer confirms
- Roster photos shown to that team's reviewer, coach and families only, as a way for people to recognise players
- Labelled-example logging from every reviewer answer
- Thumbnail chosen only from confirmed or high-confidence clips
- Metrics and dashboard: wrong-player reports per 1,000 clips; Share Rate over all generated reels; queue completion rate

### Out of scope
- Retraining or replacing the tagging model (this release uses its existing confidence score; answers are logged for later training)
- Face recognition or any biometric ID of minors
- Livestreaming, Reel Editor changes, app icon, watermark bug
- Notification send-time change (ranked #2, separate small release)
- Parents moving a clip into another player's reel directly (parents suggest; the reviewer confirms)
- Automated face matching from roster photos. Photos are for people to recognise players. Using them to train face recognition on minors would need explicit parental consent and a separate privacy review

### Where a human stays in the loop
- The reviewer decides every unsure match. The system never picks between two look-alike players on its own.
- Parents can correct any clip in their own child's reel by pointing to the right player; the reviewer confirms before it moves.
- When nobody answers, the system leaves the clip out rather than guessing.

### Acceptance criteria
1. Given a roster with #4 and #14, when a clip is tagged #4 at confidence 0.95, it is marked Needs check (look-alike rule).
2. Given a roster with #4 and no #14, #40-#49 or #41, when a clip is tagged #4 at confidence 0.95, it is not marked Needs check.
3. Given any clip with confidence below 0.85, it is marked Needs check.
4. A Needs check clip does not appear in any personal reel, reel thumbnail or auto-recap until a reviewer confirms it.
5. The reviewer check screen shows the clip, a jersey crop, and the two top candidates with name and number; assigning takes one tap and the next clip loads without a page reload.
6. "Someone else" lets the reviewer pick any rostered player; "Not our player" removes the clip from all reels.
7. At the review deadline, unresolved clips are excluded and reels are built from the rest; the reviewer sees "2 clips were left out" with a link to resolve them, and resolving later adds the clip to the next reel update.
8. A parent tapping "Wrong player?" sees the clip, a jersey close-up and the roster photos with look-alike numbers first. Choosing a player and sending removes the clip from their child's reel within 5 seconds, adds it to the reviewer's queue with "Parent's pick" on the suggested player, and counts one wrong-player report.
9. Reel thumbnails are only drawn from clips that are reviewer-confirmed or above threshold with no look-alike.
10. One notification per game to the team's reviewer, not one per clip. If the queue is untouched 12 hours after upload, the club admin gets one reminder and can review it.
11. When the reviewer confirms a parent's fix, the clip appears in the confirmed player's next reel update and the parent who sent it sees the result.
12. Every reviewer answer is stored as a labelled example with the clip id, jersey crop, model read, confidence and confirmed player.
13. A reviewer who is a parent of one of the two candidate players does not get that clip; it goes to the coach or the club admin instead.

### Top two ways this could fail after launch, and what catches it

| Failure | What it looks like | What catches it | Response |
|---|---|---|---|
| **Reviewers don't do the check** | Clips pile up and get left out; reels get thinner; players with look-alike numbers get fewer highlights than teammates | Queue completion rate per club (alert below 60% for two weeks); guardrail on median clips per player; per-player clip counts for look-alike pairs vs the rest of the roster | Club admin can review on the reviewer's behalf; tighten the rule so fewer clips need a check; move the reminder to the end of the game |
| **The model is confidently wrong** on numbers not on the look-alike list (e.g. 6/8 in motion blur) | Wrong-player reports keep coming from clips that never went to the queue | Wrong-player reports per 1,000 clips, split by "was checked" vs "not checked"; weekly sample audit of 50 high-confidence clips | Add the confused pair to the look-alike rules for that sport; raise the threshold; send the logged examples to the tagging team |

---

## Task 3. Prototype

**Live:** https://overlord-m.github.io/sidelinereel/
**Runnable file:** [`index.html`](https://github.com/overlord-m/sidelinereel/blob/main/index.html), opens offline in any browser. How to use it: [README](https://github.com/overlord-m/sidelinereel#readme).

The prototype covers the core flow of the spec in three steps, from the reviewer's side and the parent's side.

| Step | Screen | What it shows from the spec |
|---|---|---|
| 1 | **Team admin: This week** | One notification per game: "3 clips need your check", with the deadline and the rule that unchecked clips are left out (criteria 7, 10) |
| 2 | **Team admin: Who is this?** | The clip, a jersey close-up, what the model read and how sure it was, why it was flagged ("#4 and #14 are both on your roster"), and the two most likely players. One tap assigns; "Someone else" opens the roster; "Not our player" removes it (criteria 1, 5, 6) |
| 3 | **Parent: Maya's highlights** | Her goal appears only after the reviewer confirms it, with a "Checked by Priya, team admin" tag; before that, "1 more clip is on its way" (criterion 4). "Wrong player?" opens the roster photos with look-alike numbers first; the parent picks Sofia #4, the clip leaves Maya's reel with Undo, and the reviewer sees "Parent's pick" and confirms in one tap (criteria 8, 11) |

The demo data uses the exact mix-ups from the support tickets: 14 read as 4, 1 vs 11, and swapped digits (12 vs 21). The fourth clip shows failure mode 2 from the spec: the model was 93% sure and wrong, and the parent's fix is what catches it. The reviewer's "All clear" screen shows how many answers went to the tagging model.

Built with Claude Code as a single HTML file (no framework, no build step), hosted on GitHub Pages. It has phone, tablet and desktop layouts and a short walkthrough on the left that jumps to each step. Player portraits and match clips are AI-generated images. I checked it in Chrome on all three layouts and clicked through every path, including Undo and Reset.

---

## Task 4. AI workflow note

I used Claude Code throughout. It read the five materials side by side and pointed out that the wrong-player bug appears in three of them (tickets, the analytics note, and a Ridgeline parent's ticket), worked out the share rate over all reels (0.92 x 0.70 about 64%), drafted the ranking table and the spec, and built and tested the prototype in Chrome.

What I kept human: the ranking itself, the call to put livestreaming next but not now for our biggest account, how we explain that to Carla, and the pushback answers. Those are judgment calls about people and risk, and they are the part of this job I would be accountable for.

What I checked or rejected: the first build of the prototype had a bug where the reviewer's screen froze after picking a player, because two CSS animations clashed. The deadline text also mentioned a "Skip" button that didn't exist. I caught both by clicking through every path before shipping. The first parent flow was a plain "Not my kid" button. I replaced it: removing a clip without saying who it is gives nobody a fix and teaches the model nothing, so the parent now picks the right player from roster photos and the coach confirms. I also kept those photos for people only and left automated face matching of children out of scope; that needs parental consent and a privacy review, and the coach check fixes the problem without it.
