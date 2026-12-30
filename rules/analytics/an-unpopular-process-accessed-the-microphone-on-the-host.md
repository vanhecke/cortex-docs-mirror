# An unpopular process accessed the microphone on the host

ID: analytics/an-unpopular-process-accessed-the-microphone-on-the-host
Severity: Low
Type: analytics_bioc
MITRE: Audio Capture (T1123), Video Capture (T1125)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An unpopular process accessed the microphone on the host, the process can abuse this device.

## Goal

Surround recording or video capture in the workplace may leak corporate data. Surround recording or video capture of the user space can expose them to potential risks as worker extortion, sextortion, etc.

## Response

Check if the application that registered in the Microsoft privacy settings (ConsentStore in registry) is legitimate. Check if the user was aware of the use of the device.

## Variation 1: An unpopular process accessed the webcam on the host

Name: An unpopular process accessed the webcam on the host
Description: An unpopular process accessed the webcam on the host, the process can abuse this device.
