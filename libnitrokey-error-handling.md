This page is intended to evaluate the error messages returned by the libnitrokey commands used in the nitrocli commands.  Commands that are checked in the list have been evaluated.

- [x] status
- [ ] lock
- [ ] config
  - [ ] get
  - [ ] set
- [ ] storage
  - [ ] open
  - [ ] close
  - [ ] status
- [ ] otp
  - [x] get
  <details><summary></summary>

    - ```bash
      $ nitrocli otp get 12
      > Could not generate OTP: The given OTP slot is not programmed
      ```
    - ```bash
      $ nitrocli otp get 255
      > Could not generate OTP: The given slot is invalid
      ```
    - `-a`/`--algorithm` is under our control
    - no `libnitrokey` errors triggerable through `-a totp -t`
  </details>

  - [ ] set
  - [ ] status
  - [ ] clear
- [ ] pin
  - [ ] clear
  - [ ] set
  - [ ] unblock
- [ ] pws
  - If the AES key cannot be decrypted, the device should return an AES decryption error instead of an unkown error (Storage only, [issue](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/77)).
  - [ ] get
  - [ ] set
  - [ ] status
  - [ ] clear