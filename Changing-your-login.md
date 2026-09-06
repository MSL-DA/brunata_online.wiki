# Changing your Brunata login

You can change your password or move to a new email address without deleting
the integration.

## How

1. **Settings** → **Devices & services** → **Brunata**
2. Three-dot menu → **Reconfigure**
3. Enter your email and password, then submit

Nothing is saved until the login succeeds, so a mistake here doesn't break
anything.

## Just changing your password

Enter your current email with the new password. This step is optional — a
failed login also triggers Home Assistant's own re-authentication prompt — but
doing it here is faster and doesn't wait for a failure first.

## Moving to a new email address

Enter the new email and its password. If the new account reports the same
meters you already have, your sensors, devices, and history move over
untouched — only the stored address and the integration's title change.

If a meter is missing, nothing changes and you'll see:

> The account behind that email address does not report all the meters this
> integration already has, so it is a different household. Nothing was changed.

This usually means a meter was replaced and Brunata gave it a new number.
There's no way around it in that case — delete and set up the integration
again. [Open an issue](https://github.com/MSL-DA/brunata_online/issues) if
this happens; it hasn't been reported yet.

If the address already belongs to another Brunata integration you have set
up, you'll see:

> That email address is already used by another Brunata integration.
> Nothing was changed.

---

> [!IMPORTANT]
> The dialog that pops up on its own when a login fails (**re-authentication**)
> can only fix your password, not your email — it will reject a different
> address. To move to a new email, use **Reconfigure** instead.

## Related

- [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability) — what happens to sensors when a poll fails
- [Debugging](https://github.com/MSL-DA/brunata_online/wiki/Debugging) — how to produce a log if the dialog behaves unexpectedly
