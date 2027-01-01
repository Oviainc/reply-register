# Reply Register

**A local-first enquiry register for small businesses: follow-up drafts written in English, French and Spanish, an interface in 76 languages, no account, no subscription.**

**Live tool:** https://oviainc.github.io/reply-register/

![Workflow: log the enquiry, first response timer, follow-up from the record](assets/workflow.svg)

![Preview of the tool: register table and dashboard figures](assets/preview.svg)

## What we built

We built this register for the quiet way small businesses lose work: an enquiry arrives, the day moves on, and by the time anyone answers, the person who asked has already gone elsewhere. The enquiry was never refused. The reply simply never landed on time. Here, every enquiry gets logged once, timed from the moment it arrived, and followed up from its own record.

With this tool, we:

- Open on a **fictional demo business**, Verano Studio, whose demo enquiries in English, French and Spanish sit under a plainly labelled banner, so the timers, the overdue list and the follow-up drafts already have something to work on; one click clears the demo permanently and starts empty
- Log **every incoming enquiry** in one place: date and time received, channel (email, phone, web form, social, walk-in, or other), contact name, contact detail, subject, and the language of the enquiry (English, French, or Spanish)
- Keep a **live first-response timer** on every open enquiry, counting the time since it arrived, so the wait is visible on the record instead of living in memory
- Record the moment the **first response is sent**, on the enquiry itself, so the response time is a fact on the register and not a guess afterwards
- Save a **target first-response time in hours** (8 hours by default) on the business profile, and judge every open enquiry against that target and no other
- See the register at a glance on a **dashboard**: open enquiries, responded enquiries, the average first-response time across the enquiries already answered, and the count of enquiries past target
- Read the **overdue list** on the same dashboard: every open enquiry that has waited longer than the target, named with its contact, its subject, and how long it has been open
- Compose a **follow-up draft** for any open or responded enquiry, in English, French, or Spanish, built only from the record: the contact name, the subject, the business name, and either how long the enquiry has been open or when the first response went out
- **Log every follow-up on the enquiry** when a draft is composed, with its date and language, so the register shows how many times a person has already been written to, and when
- Keep a **business profile** (name and contact) that the drafts draw on, so every follow-up carries the right name and the right way back
- Record the **outcome of every enquiry**, with its date: became a customer, went elsewhere, no reply, or not a fit; an enquiry with an outcome recorded leaves the open list and the overdue list, and clearing the outcome reopens it
- Read the **Enquiry outcomes view**: every outcome counted with its share of decided enquiries, the enquiries still open, conversion among decided enquiries and among all enquiries, and the average time to an outcome, all read from the outcomes on record
- Read the **By channel view**: every channel the register has taken enquiries on, with its enquiry count, how many have a first response, the median first-response time on that channel, and how many are overdue right now, so the slowest channel is a number and not a feeling
- Read the **By language view**: every language the register has taken enquiries in, with its enquiry count, how many have a first response, the median first-response time in that language, and how many are overdue right now, so a language that waits longer is a coverage gap with a number on it and not a feeling
- Read the **By first-response target view**: every enquiry read back against the target saved on the business profile, with how many first responses landed inside it, how many landed after it, how many open enquiries are already past it, how many are still inside it, how many closed with no first response recorded, and the share of first responses that landed inside the target, so keeping the promise is a number and not a feeling
- Read the **By follow-up view**: every enquiry read back by how many follow-ups it has actually had, none yet, one, two, or three or more, with the share of enquiries followed up at least once and how many are still open with no follow-up yet, so persistence is a number and not an intention
- Read the **By month view**: every enquiry read back by the calendar month it arrived in, newest month first, with how many arrived in that month, how many have a first response, the median first-response time in that month, and its share of all enquiries, with enquiries carrying no usable date standing apart, so the trend over time is a number and not a memory
- Read the **By weekday view**: every enquiry read back by the weekday it arrived on, Monday to Sunday, with how many arrived on each day, how many have a first response, the median first-response time on that day, and how many are overdue right now, with enquiries carrying no usable date standing apart, so the day that waits longest is a number and not a feeling
- Read the **By year view**: every enquiry read back by the calendar year it arrived in, newest year first, with how many arrived in that year, how many have a first response, the median first-response time in that year, and how many are overdue right now, with enquiries carrying no usable date standing apart, so one year can be read against the year before it from the record itself
- Export and import a **JSON backup** of everything: enquiries, outcomes, follow-ups, the business profile, and the response target

## Who we built it for

Freelancers, trades, consultants, studios, shops, and small service teams who receive enquiries through more than one channel, answer them between other work, and work with contacts in more than one language. Especially teams who know enquiries go quiet, but cannot point to which ones, how long they waited, or whether anyone followed up.

## Languages, properly

The interface carries the full OVIA language set: a **76-language picker**, English as the source, the French and Spanish interface wording written by hand, and the other 73 languages running through the same translate flow as the OVIA site. Every label moves with the pick: the dashboard, the form, the register, the composer, and the settings. Each enquiry also carries its **own language**, recorded when it is logged, and follow-up drafts compose in English, French, or Spanish, chosen per draft. The wording in each of those three languages is written in that language, not passed through word-for-word machine translation.

## How the moat works

- **Your data accumulates here.** Every enquiry we log, every first response we time, and every follow-up we record makes the register a truer picture of how quickly the business actually answers. That growing, structured history is a switching cost no blank inbox can match.
- **Language depth is the niche.** Global inbox tools often add languages as a thin translation layer. We wrote the full workflow and the drafts in English, French, and Spanish from the start, and the interface carries 76 languages.
- **The timer is tied to the record.** The wait, the target, and the response all sit on the same enquiry, so lateness is read from the record itself: which enquiry is drifting, and by how much, is visible before the wait costs the work, not reconstructed from memory later.
- **Speed is read per channel.** An average across every channel hides the one channel where enquiries wait. The register reads each channel back on its own, with the median wait, so the channel that needs the work is the one the record names.
- **Speed is read per language.** An average across every language hides the one language where enquiries wait for someone who can answer in it. The register reads each language back on its own, with the median wait, so the language that needs cover is the one the record names.
- **Speed is read against the target.** An average first-response time never says whether the promise was kept. The register reads every enquiry back against the target it saved, and reports the share of first responses that landed inside it, so the promise is checked from the record, not remembered.
- **Persistence is read back, not assumed.** Most enquiries are given up on after one follow-up, while the guides put the working range at three to five before a closing message. The register reads every enquiry back by the follow-ups actually logged on it, so the enquiries nobody has chased yet are named by the record itself.
- **Time is read back, not totalled.** A single total across every month flattens the trend: a busy month hides a quiet one, and a month where speed slipped disappears inside the year. The register reads every month back on its own, from the arrival dates already on record, so month can be compared with month from the record itself.
- **Speed is read per weekday.** An average across the whole week hides the day where enquiries wait: a Friday evening and a weekend day carry a different wait from a Tuesday morning. The register reads every weekday back on its own, Monday to Sunday, with the median wait, so the day that needs cover is the one the record names.
- **Years are read back, not totalled.** A single total across every year flattens the record: a busy year hides a slow one, and a year where speed slipped disappears inside the whole. The register reads every year back on its own, from the arrival dates already on record, so the annual review compares year with year, with the seasons stripped out.
- **Outcomes close the loop.** A register that only times replies cannot say whether the replies won work. Every recorded outcome turns the register into a conversion record: which enquiries became customers, which went elsewhere, and how long a decision took, in the history of the enquiry itself.
- **Follow-ups stay honest.** A draft built only from the record can only say what the record supports: who asked, what about, and how long the wait has been. Nothing is invented to fill a template.
- **It embeds in the daily workflow.** Logging, answering, and following up are not one-off tasks; they are the daily rhythm of winning work. A tool that sits in that rhythm stays.
- **Contacts see it.** Every follow-up a contact receives was composed from a register that timed the wait, and that care is visible in the reply itself.

## Local-first and private

There is no account and no server. Everything is stored only in the browser's local storage on the device where it is used. Nothing is sent anywhere. Export a backup regularly, and import it on another device whenever needed.

## Use it

Open the tool, add the business name and contact once, set the target first-response time, and log the next enquiry the moment it arrives. No sign-up step stands in the way.

## The managed version: Never Miss a Customer

Reply Register is the free front door to **Never Miss a Customer**, the OVIA system that keeps every enquiry answered on time. The register, the timers, and the follow-up drafts live here, in the browser, at no cost, and the records stay yours. When the volume outgrows the time available for it, the managed system takes the same rhythm over: every channel watched as enquiries arrive, every first response timed against the target, every overdue enquiry raised before the wait turns into a lost customer, and follow-ups prepared from the record for each open enquiry. The tool stays free either way; the service is simply there when the work is better handed over.

## Licence

MIT, see `LICENSE`.
