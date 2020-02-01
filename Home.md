# WZL Hackathon 2020 - Team 1

This repository contains a software project involving the collection and processing of machine data from a robot arm.

Data is provided by an MQTT broker and then forwarded to an _balenaFin_ board. This board is administrated through the _balenaCloud_ and forwards data to a _ThingsBoard_ dashboard to provide a quick overview of the machine data.

The goal of this project was to create a system that makes it easy to collect data, add new machines and update existing ones with as little downtime as possible.




This documentation will guide you through the process of setting up the _balenaCloud_, preparing the _balenaFin_ boards using _balenaOS_, creating applications for your cloud managed devices using docker and connecting the setup with the _ThingsBoard_ dashboard.
