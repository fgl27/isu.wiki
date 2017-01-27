iSu 2.6
====================
* Jan/26/2017
* Looks improves
* Performance improves
* Add widgets to control SU and SELinux
* Strings and translations improves
* Add SK (Slovakian) translations, thanks to [@ja-som](https://github.com/ja-som)

iSu 2.5
====================
* Jan/26/2017
* Looks improves
* Performance improves
* Add a notification when SU is deactivated, it is persistent will only go away if clicked on "YES" or "DISMISS" or SU is reactivated, this way user can dismiss any other app notification using the "clear" notification and the iSu will be there until proper action is taken.
* Strings and translations improves

iSu 2.4
====================
* Jan/22/2017
* Looks improves
* Performance improves

iSu 2.3
====================
* Jan/08/2017
* Minor color matching improve
* Descriptions and Translation improves
* Single Toast warning (SU/SELinux) when auto activate or deactivate SU
* Minor app performance improves

iSu 2.2
====================
* Jan/05/2017
* In app reboot support for Nougat (7.1.1 only) AKA cm-14.1
* Translation improves
* General app performance improves

iSu 2.1
====================
* Jan/04/2017
* Prevent app crash in the situation were SU is unavailable.
* Minor app performance improves

iSu 2.0
====================
* Dec/28/2016
* Add a selinux Switch to app monitor
* Add support for LG2 and LG3 for the zips kernel_support and cmdline_patch
* General app performance improves

iSu 1.9
====================
* Dec/28/2016
* Improve app monitor it was not counting for a situation were SU is off but selinux is not on, and is need selinux to be on when running safety net only app
* General app performance improves

iSu 1.8
====================
* Dec/27/2016
* Add a app monitor to Activate or Deactivate SU when the chosen app starts
* General app improves
* Update string and translations

iSu 1.7
====================
* Dec/26/2016
* Add a cmdline patch for safety net pass, is on a separated .zip on download folder (Google is using kernel and bootloader arguments to determined that the user modify the SW and them prevent them from passing as safe, this add extra safe arguments to cmline and help to achieve the pass)
* General app improves
* Update string and translations
* Improve kernel support add latest changes of [Anykernel2](https://github.com/osm0sis/AnyKernel2/commits/master)
* Improve overall app function prevent warning and error and possible app crash and or malfunction

iSu 1.6
====================
* Nov/27/2016
* Improve kernel support add latest changes of [Anykernel2](https://github.com/osm0sis/AnyKernel2/commits/master)(if trying this on a Pixel device contact me on the XDA thread there is a new support for Pixel but is untested and disable by default)
* Improve overall app function prevent warning and error and possible app crash and or malfunction

iSu 1.5
====================
* Nov/12/2016
* Improve kernel support
* Downloads add two kernel support one with selinux after boot in Permissive and other with Enforcing just check the zip name and check your device in settings > About a phone SELinux Status, this is need as some CM ROM RUN with selinux in Permissive
* Improve app SU tools
* Add in app selinux patch to prevent selinux prevent app from activate SU after it have be deactivate by the app, really important at this N CM14.1 moment were selinux is blocking everything
* Translations add PT-PT and PT-BR translation
* General updates

iSu 1.4
====================
* Nov/03/2016
* Update the app for Nougat AKA cm-14.x
* Be aware the reboot support may be not be 100% I only test on a wip Nougat CM base ROM

iSu 1.3
====================
* Oct/19/2016
* Change boot startup of SU, start SU in the kernel boot to make shore ROOT is active to any app after boot (only necessary if the user reboot with SU off)
* Add a selinux switch, it will auto set selinux to enforcing if SU is disable (this is need to some Root blocker apps)
* General app improves.

iSu 1.2
====================
* Oct/10/2016
* Made the app Work with any CM ROM
* Add Boot service to start SU at boot
* Improve overall app looks
* Fix minor app problem FC when click on email or web link and the device has no email or browser app
* Improve overall recognition system prevent error from not supported kernel/SU/Devices
* Add a Easter egg or shall I say Easter Pokegg :nerd_face:
* General Improves for performance
* Implemented a Reboot Service Support using Anykernel2 from osm0sis

iSu 1.1
====================
* Oct/04/2016
* Improve overall device support
* Improve overall device looks and functions

iSu 1.0
====================
* Oct/03/2016
* Made the app work on my kernel/ROM