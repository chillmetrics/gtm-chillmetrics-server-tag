# Chillmetrics Analytics for Google Tag Manager (server tag)

Send your events to [Chillmetrics](https://chillmetrics.co/en), the analytics solution by the Chillmetrics tracking and data agency, from your Google Tag Manager server container. It follows the visitor's consent choice and does not send the visitor's IP address.

## Install
**From Chillmetrics**, in Tracking: the client, the trigger and this tag are created together in your server container, once you approve the changes.

**By hand**:
1. Import the [Chillmetrics client](https://github.com/chillmetrics/gtm-chillmetrics-client) and create a client named **Chillmetrics**.
2. Create a tag with this template. It has no setting.
3. Trigger: **Custom**, *Client Name* equals *Chillmetrics*.
4. In the [Chillmetrics web tag](https://github.com/chillmetrics/gtm-chillmetrics-tag), fill in **Server GTM URL**.

The same event sent by both paths keeps the same ID and is counted once.

## The Chillmetrics templates
- [Web tag](https://github.com/chillmetrics/gtm-chillmetrics-tag)
- [Server client](https://github.com/chillmetrics/gtm-chillmetrics-client)
- [Server tag](https://github.com/chillmetrics/gtm-chillmetrics-server-tag) (this one)

## About Chillmetrics
[Chillmetrics](https://chillmetrics.co/en) is a tracking, data and analytics agency based in Lille, France. We build reliable data collection, then turn it into dashboards, audiences and conversions. Chillmetrics is also our own analytics solution: traffic, conversions and attribution, on the web and from your server.

- [Tracking installation](https://chillmetrics.co/en/service/tracking-installation): web, app and server
- [Server-side tracking](https://chillmetrics.co/en/tracking-server-side)
- [Google Tag Manager](https://chillmetrics.co/en/service/tracking-installation/gtm-google-tag-manager)
- [Analytics audit](https://chillmetrics.co/en/service/analytics-audit) and [GDPR audit](https://chillmetrics.co/en/service/gdpr-audit)

Questions or a project? [Contact us on chillmetrics.co](https://chillmetrics.co/en).

## En français
Envoyez vos événements à Chillmetrics, solution d'analytics, depuis votre conteneur serveur Google Tag Manager, dans le respect du choix de consentement du visiteur et sans transmettre son adresse IP.

[Chillmetrics](https://chillmetrics.co) est une agence tracking, data et analytics basée à Lille. Nous fiabilisons la collecte de vos données, puis nous les transformons en tableaux de bord, audiences et conversions. Chillmetrics est aussi notre solution d'analytics : trafic, conversions et attribution, sur le web et depuis votre serveur.

En savoir plus : [installation de tracking](https://chillmetrics.co/service/installation-tracking), [conteneur GTM et data layer](https://chillmetrics.co/service/installation-tracking/gtm-google-tag-manager), [audit analytics](https://chillmetrics.co/service/audit-analytics), [audit RGPD](https://chillmetrics.co/service/audit-rgpd).
