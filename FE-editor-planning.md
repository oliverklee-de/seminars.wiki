[Kanban board for the FE editor features](https://github.com/users/oliverklee/projects/10)

März, April:

- [x] Anmeldeliste im FE-Editor

Mai:

- [ ] Die Eingrenzung von Veranstaltern, Veranstaltungsort etc. gemäß Rechtevergabe im Backend (fast done)
  - [ ] [Make it configurable in the FE user for which venues the FE user can create events in the FE editor #4433](https://github.com/oliverklee-de/seminars/issues/4433)
  - [ ] [Make it configurable in the FE user for which speakers the FE user can create events in the FE editor #4432](https://github.com/oliverklee-de/seminars/issues/4432)

Juni/Juli:

- [ ] im FE-Editor auch Zeitblöcke anlegen und bearbeiten (**blockiert durch Tickets, die Teil eines anderen Kundenprojekt sind**)
  - [ ] [Allow editing existing time slots in the FE editor #4629](https://github.com/oliverklee-de/seminars/issues/4629)
  - [ ] [Allow creating new time slots in the FE editor #4962](https://github.com/oliverklee-de/seminars/issues/4962)
  - [ ] [Allow deleting time slots in the FE editor #4961](https://github.com/oliverklee-de/seminars/issues/4961)
  - [ ] [Automatically update the begin and end date from the time slots after updating or deleting an event in the FE editor #4963](https://github.com/oliverklee-de/seminars/issues/4963)
- [ ] jemanden aus der Warteliste in die reguläre Buchung überführen (**blockiert durch Tickets, die Teil eines anderen Kundenprojekt sind**)
  - [ ] [Allow moving registrations from the waiting list to regular registrations in the FE editor #4630](https://github.com/oliverklee-de/seminars/issues/4630)

August:

- [ ] Anmeldungen im FE-Editor komplett löschen
  - [ ] [Allow deleting registrations in the FE editor #4840](https://github.com/oliverklee-de/seminars/issues/4840)
- [ ] CSV-Export im FE-Editor
  - [ ] [Quote the phone number and ZIP code fields in the CSV export #1443](https://github.com/oliverklee-de/seminars/issues/1443)
  - [ ] [Add CSV export of registrations to the FE editor #4286](https://github.com/oliverklee-de/seminars/issues/4286)
- [ ] Option, um in der FE-Editor-Liste vergangene Veranstaltungen auszublenden
  - [ ] [Add time-specific methods to `EventRepository` for the FE editor #5048](https://github.com/oliverklee-de/seminars/issues/5048)
  - [ ] [Split the FE editor lists into two lists #5049](https://github.com/oliverklee-de/seminars/issues/5049)
  - [ ] [Drop the unused `EventRepository::findPastSingleEventsAndEventDatesByOwnerUid` #5050](https://github.com/oliverklee-de/seminars/issues/5050)
  - [ ] [Allow hiding past events in the editor FE list view #5051](https://github.com/oliverklee-de/seminars/issues/5051)

September:

- [ ] bei Zeitblöcken Hinweis-Feld hinzufügen
  - [ ] [Add a multi-line-field "note" to time slots #4632](https://github.com/oliverklee-de/seminars/issues/4632)
- [ ] Veranstaltungen im FE-Editor aus- und wieder einblenden
  - [ ] [Switch the FE editor actions for events from models to event UIDs #5055](https://github.com/oliverklee-de/seminars/issues/5055)
  - [ ] [Also list hidden events in the FE editor lists #5056](https://github.com/oliverklee-de/seminars/issues/5056)
  - [ ] [Visually mark visible and hidden events in the FE editor list #5057](https://github.com/oliverklee-de/seminars/issues/5057)
  - [ ] [Allow hiding and unhiding events in the FE editor #4841](https://github.com/oliverklee-de/seminars/issues/4841)

Oktober:

- [ ] Abschlussarbeiten
  - [ ] Validierung im FE-Editor verbessern
    - [ ] [Add functional tests for the Extbase model property validations #5046](https://github.com/oliverklee-de/seminars/issues/5046)
    - [ ] [Add Extbase validation for event dates having a topic #4418](https://github.com/oliverklee-de/seminars/issues/4418)
  - [ ] Barrierefreiheits-Fixes bei onetimeaccount und im FE-Editor (um den entsprechenden Gesetze zu genügen)
    - [ ] seminars
      - [ ] [Make the checkbox groups in the FE editor accessible #4397](https://github.com/oliverklee-de/seminars/issues/4397)
      - [ ] [Replace usage of all `text-right` CSS classes with `text-end` #4569](https://github.com/oliverklee-de/seminars/issues/4569)
      - [ ] [Add `aria-required="true"` to required fields to improve accessibility #4554](https://github.com/oliverklee-de/seminars/issues/4554)
    - [ ] onetimeaccount
      - [ ] [Add `aria-required="true"` to required fields to improve accessibility #1130](https://github.com/oliverklee-de/onetimeaccount/issues/1130)
      - [ ] [Use the `aria-errormessage` attribute for error messages specific to a field #1139](https://github.com/oliverklee-de/onetimeaccount/issues/1139)
      - [ ] [Replace usage of all `text-right` CSS classes with `text-end` #1134](https://github.com/oliverklee-de/onetimeaccount/issues/1134)
  - [ ] alten Code entfernen, der jetzt nicht mehr benötigt wird
    - [ ] [Drop the "my managed events" view and the access to the list of registered persons #4641](https://github.com/oliverklee-de/seminars/issues/4641)
    - [ ] [Drop the "event manager"/"VIP" association from events #4642](https://github.com/oliverklee-de/seminars/issues/4642)
  - [ ] Handbuch updaten für die neue/geänderte Funktionalität
    - [ ] [Update the manual for the new FE editor features and the removed VIP functionality #4680](https://github.com/oliverklee-de/seminars/issues/4680)
