# Date & Time Widgets

## Description

Eight widgets around time, appointments and the sky: from the large clock over the calendar to the moon, plus alarm clock and period to set. This page says which widget is for what, what it needs and how you start. All details are on the pages of the widgets.

## The Eight Widgets

| Widget                                               | For                                                                                           | Needs                                                              |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Clock and Day View](En-DateTime-Day-View-Widget) | Time, date and sun, if you like with appointments and the next holiday                        | Nothing; for appointments a list of them                           |
| [Day Ring](En-DateTime-Day-Ring-Widget)           | The day as a 24-hour ring with day, night and appointments, or as an analogue clock face      | Nothing; for appointments a list of them                           |
| [Points in Time](En-DateTime-Points-Widget)       | How long until or since something: collection days, a device's remaining time, an open window | One data point per entry                                           |
| [World Clock](En-DateTime-World-Clock-Widget)     | The time at several places of the world, with time difference and day and night               | Nothing                                                            |
| [Alarm Clock](En-DateTime-Alarm-Widget)           | Set an alarm time with weekdays and switch it on or off                                       | Data point of the alarm time and a script or adapter that triggers |
| [Period](En-DateTime-Period-Widget)               | Set a period from–until and see whether it is running                                         | Data points for from and until                                     |
| [Calendar](En-DateTime-Calendar-Widget)           | A month with appointments and holidays; a tap shows a day                                     | Nothing; for appointments a list of them                           |
| [Sun & Moon](En-DateTime-Sun-Moon-Widget)         | The moon with its phase, its cycle or the sun over your house                                 | The location from ioBroker                                         |

All eight sit in the palette group "Widget collection · Date & time" (set `vis-2-widgets-collection-datetime`) and need **vis-2 2.20.5 or newer**.

## Which Adapter Fits?

The widgets know no adapters. They read **forms**, that is how a value stands in the data point. Which adapter works right away, which one needs a setting and which one does not work is listed under [Adapters and Formats](En-DateTime-Adapters).

*   **Appointments:** a list from ical or from a [script of your own](En-DateTime-Day-View-Widget#appointments-from-a-script).
*   **Holidays:** the adapter feiertage or public-holidays, or a holiday calendar in ical.
*   **No adapter needed:** World Clock and Sun & Moon calculate by themselves.

## Quick Start

1.  Drag the **clock with the day view** from the palette group "Widget collection · Date & time" into the view. It shows time, date and sun at once.
2.  Enter your location in the system settings of ioBroker if it is missing. The widgets calculate sun and moon from it.
3.  For appointments choose the **List of appointments** in the attribute panel, for ical the data point `data.table`.
4.  For collection days, remaining times and the like drag the **points in time** into the view and choose one data point per entry. The widget sets how it reads it by the object.
5.  For alarm clock and period create data points of your own, e.g. under `0_userdata.0`, and bind them. What is to happen then is done by a script, see [Triggering with a Script](En-DateTime-Alarm-Widget#triggering-with-a-script) and [For Scripts](En-DateTime-Period-Widget#for-scripts).

The [AI assistant](En-AI-Assistant#date-and-time-widgets) also creates the widgets for you.

## What the Widgets Write

*   **Day view, day ring, points in time, world clock, sun & moon:** only read.
*   **Calendar:** only the date you bind, and only on a tap on a day.
*   **Alarm clock and period:** only the data points you bind, and only when somebody operates the widget. Never bind data points of a device that mean something else.

## Common Rules

*   **Time:** It comes from the device the view runs on, or from the server if you like, see [Time of the Server](En-DateTime-Day-View-Widget#time-of-the-server) and [Time Zone](En-DateTime-Day-View-Widget#time-zone).
*   **Size stages:** Each widget arranges its content by its area. Very small, it shows a tile that opens the [mini dialog](En-DateTime-Day-View-Widget#mini-dialog) on a tap.
*   **Colors:** The widgets have no color fields of their own; each coloring comes from the theme, see [Colors](En-DateTime-Day-View-Widget#colors) for the day view and the [Theme Studio](En-Theme-Studio).
*   **Frame:** The widgets use the collection's [widget frame](En-Home#widget-frame); which common fields they hide is stated on each page.

## Related Pages

*   [Home](En-Home) — common settings and widget frame
*   [Adapters and Formats](En-DateTime-Adapters) — which adapter fits which widget
*   [Theme Studio](En-Theme-Studio) — colors, font and frame presets of all collection widgets
*   [AI Assistant](En-AI-Assistant#date-and-time-widgets) — set ID and example prompts for the date & time widgets
