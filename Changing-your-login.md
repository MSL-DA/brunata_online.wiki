# Changing your Brunata login

Two things about your login can change: the **password**, and the **email
address** the account is reached under. Both are changed in the same dialog,
and neither requires deleting the integration.

## Opening the dialog

1. Go to **Settings** → **Devices & services** → **Brunata**
2. Click the three-dot menu on the integration card
3. Choose **Reconfigure**

You will be asked for an email address and a password. The address field is
filled in with the one currently stored — leave it alone if only the password
changed.

The integration logs in with whatever you submit before it writes anything. A
rejected password is reported in the dialog and nothing is stored, so a typo
costs you nothing.

---

## Changing the password

Change the password in Brunata Online first, then hand the new one over here.

You do not have to. The integration polls once an hour, and when a poll fails
on the old password Home Assistant raises a **Re-authentication required**
notification that leads to the same result. The dialog above simply saves you
up to an hour of a broken integration and a notification about something you
have already fixed.

---

## Changing the email address

If your Brunata account is reached under a new address, type it into the
address field along with the password that belongs to it.

The alternative — deleting the integration and setting it up again — works, but
it **starts every meter's history from zero**. Home Assistant's long term
statistics are tied to the entities the old integration created, and those
disappear with it. Moving the address keeps them.

### What is kept, and what changes

| | |
|---|---|
| Sensor history and long term statistics | Kept, unbroken |
| Entity IDs, device pages, dashboard cards, automations | Unchanged |
| Placement labels and meter numbers | Unchanged |
| The address stored, and the title in the integrations list | Updated to the new address |

### The one requirement

The new account has to report **every meter this integration already has a
device for**. That is what makes it the same household rather than a different
account that happens to belong to you.

If even one is missing, the flow stops and nothing is changed:

> The account behind that email address does not report all the meters this
> integration already has, so it is a different household. Nothing was changed.

The reason for stopping rather than doing as much as possible: a meter the new
account does not report would become a new sensor with a new identity, and the
old one would be left in place with no data behind it. Nothing in the interface
would say so, and you would find out in the Energy dashboard months later.

**If you get this and you believe the account is right**, the most likely cause
is that a meter was replaced around the same time and Brunata issued it a new
number. There is no way to move the entry in that case — delete the integration
and set it up again, accepting that the history starts over. Please also
[open an issue](https://github.com/MSL-DA/brunata_online/issues): this has never
been observed, and the log line naming the missing meters is the only thing that
would show what Brunata did.

### If the address is already in use

> That email address is already used by another Brunata integration.
> Nothing was changed.

You have two Brunata integrations set up, and the address you typed belongs to
the other one. Remove that one first if it is the one you no longer want.

---

> [!NOTE]
> **The re-authentication dialog is not the same thing**
>
> When credentials stop working, Home Assistant opens a dialog of its own that
> also asks for an address and a password. That one only accepts the address
> already stored — entering a different one aborts with *This email belongs to
> a different account*.
>
> That is deliberate. It appears on its own, unasked, so an address typed into
> it is far more often a mistake than a decision. Moving to a new address is a
> decision, and it is made in the **Reconfigure** dialog, which you open
> yourself.

---

## Related

- [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability) — what happens to sensors when a poll fails
- [Debugging](https://github.com/MSL-DA/brunata_online/wiki/Debugging) — how to produce a log if the dialog behaves unexpectedly
