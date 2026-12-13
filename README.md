# GPS Device Monitoring with DDS

> Project description only. This repository documents the monitoring concept and my contribution. It does not contain employer or client code, device identifiers, location data, or confidential material.

## Problem

Distributed GPS devices need to publish location and status updates so monitoring components can consume them reliably and react to changes without tight coupling between devices and consumers.

## My contribution

- Designed device monitoring around DDS publish-subscribe communication
- Modelled device status and location updates as published topics
- Separated device publishers from monitoring subscribers so components could evolve independently
- Focused on timely status visibility for monitored devices

## Stack

- GPS devices
- DDS (Data Distribution Service)
- Publish-subscribe messaging
- Device monitoring

## Notes

No real device identifiers or location traces are published here.

## Author

Vamsi Krishna Bathula - https://github.com/vamsikrishnab786
Portfolio: https://pink-noell-96.tiiny.site/
LinkedIn: https://www.linkedin.com/in/bathulavk
