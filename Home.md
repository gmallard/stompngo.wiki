As time goes on, miscellaneous stompngo documentation will be presented here,

Notes on Subscribe and MessageData Channels
===========================================

* Subscribe and MessageData. See [Subscribe and MessageData](wiki/subscribe-and-messagedata).

Notes on Server Logging
=======================

* ActiveMQ. See [ActiveMQ Logging](wiki/activemq-logging).
* Apollo. See [Apollo Logging](wiki/apollo-logging).

Running Tests
=============

The author runs tests using the scripts below.

* Short Tests. See See [Short Tests](wiki/short-tests).
* Lengthy Tests. See See [Lengthy Tests](wiki/lengthy-tests).
* Heartbeat Race Tests. See See [Heartbeat Race Tests](wiki/heartbeatraces-tests).

RECEIPTs
========

Receipts are ***never*** received on a subscription unique MessageData channel.
They are ***always*** queued to the shared connection level
stompgo.Connection.MessageData channel.

The reason for this behavior is 
because RECEIPT frames do ***not*** contain a *subscription* Header 
(per the STOMP specifications).

See the https://github.com/gmallard/stompngo_examples package for several
examples.

Heart Beats
===========

See [Heat Beats](wiki/Heart-Beats) for guidance on using STOMP heartbeats.

Issue 25 Notes
==============

See [Issue 25 Notes](wiki/Issue-25) for notes on issue 25, and a STOMP protocol extension to address the original issue.


