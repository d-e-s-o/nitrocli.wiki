Feel free to add tasks to the list or check off completed ones. Release critical tasks should have an associated issue.

*Before* taking on a work item, check whether it is still unassigned and put your name in place. Dependencies are (currently) indicated by increasing the indentation (won't work for multiple dependencies).

* [ ] ([@d-e-s-o][]) adjust [`nitrokey-test`](https://github.com/d-e-s-o/nitrokey-test) to work with Librem Key
* [x] ([@d-e-s-o][]) restructure `storage` command ([#80])
  * [x] ([@d-e-s-o][]) changing of the read-write state of the unencrypted volume
    * [ ] (unassigned) export firmware
* [x] ([@robinkrahl][]) add API for changing encrypted volume state to `nitrokey`
  * [ ] (unassigned) changing of the read-write state of the encrypted volume
* [ ] (unassigned) enabling of firmware upgrade mode
* [ ] (unassigned) change of update (firmware?) PIN
* [ ] (unassigned) Add `--only-aes-key` option to `reset` command ([#69])
* [x] ([@robinkrahl][]) [see [#24]] We need a function to connect to a Nitrokey specified by either serial number or USB device – see also [Nitrokey/libnitrokey#138][]
  * [x] ([@robinkrahl][]) Add a `--serial-number` and maybe a `--usb-path` option to `nitrocli` ([#119][], [#122][])
  * [ ] (unassigned) Change `nitrokey-test` to check for environment variable and invoke tests on correct device
* [ ] ~~(unassigned) build AES key~~
  * *I’m not entirely sure why this is crossed out.  Currently we build the AES keys after the factory reset.  Still, there is a use case for a separate build-keys command, e. g. after a factory reset using gnupg.  (I think you might even have to do this for new Nitrokey devices, but I’m not sure.)  We just have to make sure that we don’t run into [these](https://github.com/Nitrokey/nitrokey-storage-firmware/issues/80) [issues](https://github.com/Nitrokey/nitrokey-pro-firmware/issues/57), but I think that should be fine as we don’t execute the factory reset directly before the key generation.  —robinkrahl, 2020-09-10*
  * *We had this discussion over in [issue #69](https://github.com/d-e-s-o/nitrocli/issues/69) where we decided to ditch an external facing command* (d-e-s-o, 2020-10-07)
* [ ] (unassigned) add more fields to status output
* other nitrokey functions that we currently do not use:
  * `Storage::clear_new_sd_card_warning`
  * `Storage::get_production_info`
  * `Storage::wink`

### Completed

* [x] ([@d-e-s-o][]) hidden volumes
* [x] ([@d-e-s-o][]) ~~[nitrokey-test][]: support `nitrokey::DeviceModel` parameter~~
  * [x] ([@d-e-s-o][]) refactor program to allow for intercepting of stdout/stderr
    * [x] ([@d-e-s-o][]) add first integration test
      * [x] ([@d-e-s-o][]) add non-interactive passphrase query ([#27])
        * [x] ([@d-e-s-o][]) add tests for `config` command
        * [x] ([@d-e-s-o][]) add tests for `lock` command
        * [x] ([@d-e-s-o][]) add tests for `otp` command
        * [x] ([@d-e-s-o][]) add tests for `pin` command
        * [x] ([@d-e-s-o][]) add tests for `pws` command
        * [x] ([@d-e-s-o][]) add tests for `storage` command
* [x] ([@robinkrahl][]) add `--model` option to select the device model to connect to
* [x] ([@robinkrahl][]) add `--format` option to `otp set` and support base32 secrets ([#46][])
* [x] ([@d-e-s-o][]) prototype extension mechanism ([#50][])
  * [x] ([@d-e-s-o][]) prototype a OTP CSV export plugin in Python ([#52])
* [x] ([@robinkrahl][]) factory reset ([#71][])
* [x] ([@robinkrahl][]) implement `-V`/`--version` option for querying the program version
* [x] ([@d-e-s-o][]) provide shell completion support for commands & arguments ([#57][])
* [x] ([@robinkrahl][]) provide a command that fills the SD card with random data (`nitrokey::Storage::fill_sd_card`)  ([#125][])
* [x] ([@robinkrahl][]) provide a command that shows SD card usage (`nitrokey::Storage::get_sd_card_usage`) ([#124][])

[@d-e-s-o]: https://github.com/d-e-s-o
[@robinkrahl]: https://github.com/robinkrahl
[nitrokey-test]: https://github.com/d-e-s-o/nitrokey-test
[#24]: https://github.com/d-e-s-o/nitrocli/issues/24
[#27]: https://github.com/d-e-s-o/nitrocli/issues/27
[#46]: https://github.com/d-e-s-o/nitrocli/issues/46
[#50]: https://github.com/d-e-s-o/nitrocli/issues/50
[#52]: https://github.com/d-e-s-o/nitrocli/issues/52
[#57]: https://github.com/d-e-s-o/nitrocli/issues/57
[#69]: https://github.com/d-e-s-o/nitrocli/issues/69
[#71]: https://github.com/d-e-s-o/nitrocli/pull/71
[#80]: https://github.com/d-e-s-o/nitrocli/issues/80
[#119]: https://github.com/d-e-s-o/nitrocli/pull/119
[#122]: https://github.com/d-e-s-o/nitrocli/pull/122
[#124]: https://github.com/d-e-s-o/nitrocli/pull/124
[#125]: https://github.com/d-e-s-o/nitrocli/pull/125
[Nitrokey/nitrokey-storage-firmware#84]: https://github.com/Nitrokey/nitrokey-storage-firmware/issues/84
[Nitrokey/libnitrokey#138]: https://github.com/Nitrokey/libnitrokey/pull/138