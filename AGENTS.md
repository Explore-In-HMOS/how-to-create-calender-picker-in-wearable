# How To Create Calendar Picker in Wearable

HarmonyOS smart watch codelab with a custom calendar picker. The page shows the current month as a 7-column grid (previous and next month days in gray, weekends in red, days with calendar events underlined in orange); tapping the "Mon, YYYY" header opens a dialog with a year list and a month list to jump to another month. Events come from the device's default calendar through Calendar Kit. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, plus `.ts` helpers |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Calendar Kit (`calendarManager`), Ability Kit (`abilityAccessCtrl`, `bundleManager`), ArkUI (`CustomContentDialog`), Basic Services Kit, Performance Analysis Kit |
| Third-party packages | `dayjs` `^1.11.13` (`entry/oh-package.json5`) |
| Permissions (declared) | `ohos.permission.READ_CALENDAR`, `ohos.permission.WRITE_CALENDAR` |
| Permissions (requested at runtime) | The two above plus `READ_WHOLE_CALENDAR`, `WRITE_WHOLE_CALENDAR` (`services/PermissionHandler.ets`) |
| Bundle name | `com.hmosdemos.wearable.how_to_create_calendarpicker` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Checks permissions, hosts `SmartCalendarPicker` |
| `entry/src/main/ets/components/SmartCalendarPicker.ets` | Month grid, header, year/month dialog, builds the day list |
| `entry/src/main/ets/components/YearMonthSelector.ets` | Year list (1900 to current + 50, `LazyForEach`) and month list |
| `entry/src/main/ets/services/CalendarService.ets` | Singleton over `CalendarManager`: default calendar, days of a month with `hasEvents`, sample `addEvent()` (unused) |
| `entry/src/main/ets/services/EventService.ets` | `getEvents()` wrappers |
| `entry/src/main/ets/services/PermissionHandler.ets` | Check, request and open settings for calendar permissions |
| `entry/src/main/ets/models/` | `GlobalContext` (ability context saved in `EntryAbility`), `YearDataSource`, `YearItem` |
| `entry/src/main/ets/viewmodels/` | `ListDataSource` for the grid; `Event.ets` view model (unused) |
| `entry/src/main/ets/lib/` | `constants.ts` (`MONTHS`, `WEEK_DAYS`), `types.ts` (`MonthDay`), `utils.ts` (dayjs formatting) |

## Gotchas

- `EntryAbility` must call `GlobalContext.saveContext()` before `CalendarService` or `PermissionHandler` is first used; both read the context in `getInstance()`.
- `getDaysInMonth()` calls `date.setDate()` on the date passed in, and checks events per day by reading all events of the calendar each time; slow with many events.
- The grid is built from the previous month's tail, the current month and the next month's head so it always starts on Sunday (`WEEK_DAYS` starts with `Su`).

## Build and run

1. Open the repository root in DevEco Studio 6.0.0 or later; the first sync runs `ohpm install` for `dayjs`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch and grant calendar access. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Every permission requested in code must also be declared in `module.json5`.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
