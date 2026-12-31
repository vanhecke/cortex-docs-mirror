# An unpopular process accessed the microphone on the host
Sev: Low
Tactic: Collection (TA0009)
Tech: Audio Capture (T1123); Video Capture (T1125)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/an-unpopular-process-accessed-the-microphone-on-the-host

## Description

An unpopular process accessed the microphone on the host, the process can abuse this device.

## Attacker's goals

Surround recording or video capture in the workplace may leak corporate data. Surround recording or video capture of the user space can expose them to potential risks as worker extortion, sextortion, etc.

## Investigative actions

Check if the application that registered in the Microsoft privacy settings (ConsentStore in registry) is legitimate. Check if the user was aware of the use of the device.

## Variations (fields that differ from the rule above)

### An unpopular process accessed the webcam on the host

**Description:**
An unpopular process accessed the webcam on the host, the process can abuse this device.
