# Running tests

## List available tests

Quicktest can list all the available tests.

`quicktest --list-tests`

```text
./quicktest --list-tests
Available test cases
OS             Release / Edition    Test case                                     Short description
alpine         v3.11                test_boot_to_login                            # Test we can boot to the login screen and login and out then shutdown
alpine         v3.19                test_boot_to_login                            # Test we can boot to the login screen and login and out then shutdown
ubuntu         24.04                test_boot_to_live_environment                 # Boot to live environment
ubuntu         24.04                test_install_entire_disk_with_defaults        # Install Ubuntu 24.04 using defaults
ubuntu         daily-live           test_boot_to_live_environment                 # Boot to welcome screen
ubuntu         daily-live           test_install_entire_disk_with_defaults        # Install Ubuntu daily live (oracular) using defaults
ubuntu         daily-live           test_install_entire_disk_with_defaults_fde    # Install Ubuntu daily live (oracular) using defaults and encryption
ubuntu-mate    24.04                test_boot_to_live_environment                 # Boot to live environment
ubuntu-mate    24.04                test_install_entire_disk_with_defaults        # Install Ubuntu MATE 24.04 using defaults
ubuntu-mate    daily-live           test_boot_to_live_environment                 # Boot to live environment
ubuntu-mate    daily-live           test_install_entire_disk_with_defaults        # Install Ubuntu MATE daily live (oracular) using defaults
```

## Testing Ubuntu 24.04

Currently, `quicktest` runs tests for Ubuntu 24.04 by default (this is subject to change). So the following command will run this test in an Ubuntu 24.04 virtual machine.

`quicktest test_install_entire_disk_with_defaults`

## Testing other releases

The same test name is also available for other flavours and releases. To override the default, specify on the command line. For example, this will run a full installation from start to finish, on Ubuntu MATE 24.10 - using the daily-live image.

`quicktest test_install_entire_disk_with_defaults ubuntu-mate daily-live`

