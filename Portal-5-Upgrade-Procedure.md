This document tells what to do when you have an instance of the [EDRN Portal](https://edrn.nci.nih.gov/) that's ready for upgrading, including at the production site, `https://edrn.nci.nih.gov`.

# Background

The EDRN portal uses the [Plone](https://plone.org/) content management system which itself is made of a large number of [Python](https://python.org/) software components, Plone add-ons (more Python components), as well as content database. Upgrading Plone is another process not described here; what we're talking about is upgrades to the custom software that the [Informatics Center](https://github.com/EDRN/) has developed to turn a Plone site into the EDRN site.

Because the EDRN-custom software are just Plone add-ons, we use the same upgrade procedure as for any other Plone add-on—with a few bonus steps.


# Procedure

The process to upgrade an EDRN site generally takes three steps:

1.  Upgrade add-ons
2.  Ingest RDF
3.  Remove the development warning banner


## Upgrading Add-ons

When new EDRN software is installed (or a Docker image created), and started, the Plone add-ons control panel will list that upgrades are available to the EDRN add-ons. The following tells how to upgrade an instance of the EDRN Portal:

1.  Log in as a user with Manager privileges to the EDRN site (such as one in the "Super User" group or the Zope "Manager" user).
2.  Click "Site Setup".
3.  Click "Add Ons".
4.  Click the "Upgrade" button for any Plone add-on that's available, one at a time.

In general, you may see upgrades for several EDRN add-ons dependencies, such as `eea.facetednavigation` or `collective.js.jqueryui`. Do these first. Then do the EDRN-specific add-ons, if available in the following order:

1.  `edrn.theme`
2.  `edrnsite.portlets`
3.  `edrnsite.policy`
4.  `eke.knowledge` ⚠️ This one may take a *long* time as it usually—but not always—reindexes the entire content database.

Note that if your browser shows a  timeout waiting for an add-on upgrade to complete, it doesn't mean the process has failed. It just takes a long time. Check the server's log file to see if it's going well.


## Ingesting RDF

Much of the content in the EDRN portal comes from data distributed in [RDF](https://www.w3.org/RDF/). After upgrading, you'll need to manually run a fresh ingest of that RDF data so the latest content is available on the site.

To do so:

1.  Log in as a user with Manager privileges to the EDRN site (such as one in the "Super User" group or the Zope "Manager" user).
2.  Click "Site Setup".
3.  Click "EKE Controls".
4.  Check the box by "Enable Ingest" and click Save.

Then trigger the ingest by visiting the root of the site and appending `/@@ingestRDF` to the URL.

🕰 Note: this process takes a long time—well over an hour—and your browser will show a timeout before you see any results. Don't fret, though. Just check the server's logs to see if it's going OK.


## The Development Warning Banner

We run many copies of the EDRN portal, such as on developers' systems, in the JPL test environment, `tumor.jpl.nasa.gov`, in the JPL demonstration environment from `edrn-docker.jpl.nasa.gov`, and in three separate instances at NCI (dev, stage, and production). So it makes sense that we need to show a warning banner to passers-by that they may not be viewing the official, production portal. That banner appears by default.

So on production, though, it needs to be disabled:

1.  Log in as a user with Manager privileges to the EDRN site (such as one in the "Super User" group or the Zope "Manager" user).
2.  Visit the root of the site and add `@@manage-viewlest`.
3.  For the viewlet `edrn.devwarning`, click "Hide".


