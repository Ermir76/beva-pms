# Beva PMS

I adapted [Kamra PMS](https://github.com/Kamra-PMS/kamra-pms) for a family hotel in Sarandë, Albania. Guests can book in their own language. At the front desk, the team needs two answers at a glance. **Who is arriving, and how much have they paid?**

[![Beva PMS on desktop and mobile. Open the 49-second demo.](media/cover.png)](https://raw.githubusercontent.com/Ermir76/beva-pms/main/media/beva-pms.mp4)

**[Watch the demo](https://raw.githubusercontent.com/Ermir76/beva-pms/main/media/beva-pms.mp4)** · [Open the video file on GitHub](media/beva-pms.mp4) · 49 seconds · 1080p · English captions · Silent

The video starts with a screen recording of the guest site and continues with screenshots from separate local tests. All guests, prices and transactions are fictional. The room images are illustrations.

## From a room search to the front desk

I built the guest experience around Kamra’s existing booking engine. The site supports **10 languages** and gets availability and prices directly from the PMS. Here, two guests select three nights and see the full price in Albanian lek (ALL) before entering any personal details. The recording stops before submission.

![A three-night stay for two with a total of 3,300 ALL and a room illustration](media/room-selection.png)

In an earlier test, I submitted one booking from a desktop browser and another from an Android emulator. Both appeared in reception’s reservation list with Website as their source. The two stays were worth **6,600 ALL**. The advance payment column still showed **0 ALL** for each.

![Two confirmed website reservations for 3,300 ALL each with no advance payments](media/reservations.png)

## Checking the bill at checkout

For a separate walk-in stay, I tested a split payment. The guest paid 400 ALL in cash and 700 ALL by bank transfer. The bill shows both entries, a total of 1,100 ALL and a zero balance. This is an internal test document.

![Closed test bill with both payments listed and no balance due](media/checkout.png)

## Tools for the hotel team

I added an Albanian handbook covering 132 tasks in 11 chapters. Staff can look up a task from inside the PMS. I also built a separate owner report and tested access by role. Reception could open the daily desk view. Only the owner reader and hotel administrator could open the report in these tests.

![Mobile previews in Albanian showing the handbook, reception dashboard and owner report](media/team.png)

I built a content editor so managers can update the guest site one language at a time. They can preview a draft and restore an earlier version. If two people edit the same draft, the editor rejects an outdated save. This example shows the Swedish version.

![Website editor inside the PMS with a Swedish draft and page preview controls](media/editor.png)

## Engineering and validation

I used React and TypeScript for the interface, Python and Frappe for the application logic, and MariaDB for the local pilot. I kept Kamra’s reservation and billing workflows and extended the system with Albanian localization, website editing, staff guidance and reporting.

| Area | Local test results |
| --- | --- |
| Handbook and owner report | 12 handbook checks and 6 owner access checks passed across desktop and mobile browser layouts. The report was checked on a day with no transactions. |
| Booking emails | Five offline cases passed, covering new bookings, changes, cancellations, duplicates and link-only messages. Live channel synchronization remains unverified. |
| Albanian fiscalization | Six offline protocol tests passed, including XML schema validation. Production certification is pending. |

## Credits

Beva PMS is an independent adaptation of [Kamra PMS](https://github.com/Kamra-PMS/kamra-pms), licensed upstream under [Apache 2.0](https://github.com/Kamra-PMS/kamra-pms/blob/v2.8.13/license.txt). This portfolio contains only the case study and demo media. The implementation stays private.

The coastal photograph is [Ksamil, Albania – beach.JPG](https://commons.wikimedia.org/wiki/File:Ksamil,_Albania_-_beach.JPG) by Pudelek (Marcin Szala), via Wikimedia Commons. The cropped and resized photograph remains under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
