This page is intended to evaluate the error messages returned by the libnitrokey commands used in the nitrocli commands.  Commands that are checked in the list have been evaluated.

- [x] status
- [x] lock
- [x] config
  - [x] get
  - [x] set
- [ ] storage
  - If no AES key is present, a distinct error code should be returned ([issue](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/82)).
  - It is questionable whether closing an already closed encrypted volume should go through just fine.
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
  - [x] clear
  - [ ] set
  - [ ] unblock
- [ ] pws
  - If the AES key cannot be decrypted, the device should return an AES decryption error instead of an unkown error (Storage only, [issue](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/77)).
  - If no AES key is present, a distinct error code should be returned ([Pro issue](https://github.com/Nitrokey/nitrokey-pro-firmware/issues/55), [Storage issue](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/82)).
  - When accessing a slot that is not programmed, an appropriate error code should be returned instead of an empty string ([Pro issue](https://github.com/Nitrokey/nitrokey-pro-firmware/issues/56), [Storage issue](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/81)).
  - When a string is too long the error message does not indicate which string that is
    ```bash
    $ nitrocli -m pro pws set 1 pws-test-new login-test pass0rd
    > Could not write PWS slot: The supplied string is too long
    ```
  - [ ] get
  - [ ] set
  - [ ] status
  - [ ] clear

Other:
- Fail firmware export if unencrypted volume is not writable ([issue](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/69)).
- Return appropriate error if the slot number is invalid when creating a hidden volume ([issue](https://github.com/Nitrokey/libnitrokey/issues/147)).