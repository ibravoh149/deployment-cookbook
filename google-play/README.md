# Google Play: the closed test and its testers

A **personal** developer account created after 13 November 2023 can't publish straight to the Play Store. It must
first run a **closed test** with at least **12 testers** who stay opted in for **14 days in a row**, and only then
apply for production. Older personal accounts and organisation accounts don't have this rule: for them, sections 2
and 3 are still a handy way to run a test, but the 14 days don't apply.
This recipe covers the parts done for real so far: the testers' group and the track. The release, Google's review
and the production application follow once they're done.

Before you start: a Play Console developer account, the app created in it (**Create app**), and an Android build
(`.aab`). With Expo, [../expo-eas/](../expo-eas/) makes the build.

## 1. What the 12-testers rule means in practice

- Count on people dropping out: invite **15 to 20**. Developers who fell below 12 report that the 14 days started
  again.
- Testers need the **Google account** they use on their Android phone.
- Where to find them: people you know with an Android phone, and tester-swap communities (developers testing each
  other's apps for the 14 days; read each community's rules first).
- You can start gathering people before the test exists and send the links once Google has approved the track.

## 2. A Google Group for the testers

Play Console lets testers in by **email lists** or by **Google Groups**. A group is easier once you have more than a
handful: people join on their own, you don't type each address into Play Console, and removing someone is one
click.

1. **groups.google.com → Create group**, signed in with the account that should own it.
2. **Group info:** a name (`<App> testers`), an email (`<app>-testers`, giving `<app>-testers@googlegroups.com`),
   a one-line description ("Testers for the <App> Android closed test").
3. **Privacy settings.** The sliders run, left to right: group owners, group managers, group members, anyone on
   the web.

   | Setting | Set to | Why |
   |---|---|---|
   | Who can search for group | Anyone on the web | So a tester opening your link can find and join the group (see below) |
   | Who can join group | Anyone can join | Testers join on their own, no waiting for you |
   | Who can view conversations | Group members | |
   | Who can post | Group managers | Testers can't mail everyone |
   | Who can view members | Group managers | Testers can't see each other's email addresses |

   "Anyone on the web" plus "Anyone can join" means anyone who finds the group in Groups search can join it, and
   joining gives access to the test build. That's fine for a closed test, but it isn't private. If you'd rather
   keep it hidden, leave search at **Group members** and change it only if testers can't open the link.

4. **Add members:** leave it empty for now and click **Create group**. You, the owner, are its first member.

The link to hand out is `https://groups.google.com/g/<app>-testers`.

You can still bring people in yourself: the group → **People → Members → Add members**, either as an invitation
(they accept by email) or with **Directly add members** ticked (they're in at once; only for people who said yes).

## 3. The closed testing track

Play Console → **Test and release → Testing → Closed testing**. A track named **Closed testing - Alpha** already
exists; open it with **Manage track**. Its checklist: select countries, select testers, create a release, preview
and confirm, send to Google for review.

**Testers tab:**
1. Choose **Google Groups** and enter `<app>-testers@googlegroups.com`.
2. **Feedback URL or email address:** where testers send feedback, for example your contact address
   ([../cloudflare/](../cloudflare/) section 4 makes one).
3. **Save** (bottom right).

> **Snag: it's email lists *or* Google Groups, not both.** The Testers tab has one radio button for each. Switching
> to Google Groups stops the email lists from counting for this track, so anyone on a list who isn't in the group
> loses access. Put everyone in the group first, then switch.

> **Snag: the join links stay greyed out.** "How testers join your test" shows **Join on Android** and **Join on
> the web** with a **Copy link** each, greyed out and the note "Links will be shown here when you publish your
> app". With no release on the track they stay grey (seen); they appear once a release is published to the track
> (and, it seems, reviewed by Google). Recruit with the group link in the meantime.

Play Console also notes that until the app's setup is complete and reviewed, testers see a temporary name when
downloading: your package name followed by "(unreviewed)".

## 4. What each tester does (once the links work)

From Google's help and other developers' reports; not yet seen for real here.

1. Joins the Google Group with the Google account on their phone.
2. Opens the opt-in link (**Join on the web**) and taps **Become a tester**.
3. Installs the app from the Play Store link on that page (it can take a few minutes to appear).
4. Keeps it installed and stays in the group for **14 days**. Leaving the group or opting out drops them from the
   count.

Play Console shows the opted-in count and the days. Google's production application later asks how testers used
the app and what you changed after their feedback, so keep notes as it comes in.

## Still to come

Creating the release (the first `.aab` is uploaded by hand in Play Console), Google's review of the track,
counting the 14 days, and **Apply for production**. They get written here once done for real.
