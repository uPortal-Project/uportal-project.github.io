# Why uPortal 6 Removes Portlet Support

uPortal 6 removes support for hosting JSR-286 portlets. This page records why,
because the reason is not a preference — it is the absence of any maintained
path forward.

## The short version

uPortal cannot host portlets on a modern Java stack, because the two upstream
components that make portlet hosting possible have both stopped. Neither is
maintained by this project, and neither is coming back.

## The container: Apache Pluto

uPortal embeds Apache Pluto as its portlet container. Pluto is a subproject of
Apache Portals.

Per the [Apache Attic](https://attic.apache.org/projects/portals.html), Portals
"became a Top Level Project in February 2004, retired in September 2025 and the
move to the Attic was completed in November 2025". The `pluto-dev`, `pluto-scm`
and `pluto-user` mailing lists are listed there as read-only archives.

A project in the Attic receives no releases, no fixes and no security patches.

uPortal embeds Pluto 2.1.0-M3, the last release in the `javax.portlet`
namespace. Pluto 3.x exists, but it implements `jakarta.portlet` — a different
container contract, not a drop-in upgrade. Because the project is retired, no
migration path between the two will be built.

## The bridge: PortletMVC4Spring

The portlet fleet is built on Liferay's PortletMVC4Spring, which bridges Spring
MVC to the portlet API.

Liferay did the modernization work. The repository contains a `6.0.0-M1` tag and
a commit titled "Upgrade to Jakarta EE 10, Jakarta Portlet 4.0, and Spring 6",
dated 2025-09-24. Then it stopped. That milestone was never published to Maven
Central — the highest version available there is 5.3.4 — and the repository has
had no commits since that day.

An artifact that exists only as a git tag cannot be depended on.

## Why these two compound

These are not independent problems that could be solved one at a time.

PortletMVC4Spring 6.0.0-M1 targets **Jakarta Portlet 4.0**. Running it requires a
maintained Jakarta portlet container. That is precisely what the Attic removed.

So even in the best case — Liferay resuming work and publishing 6.0.0 tomorrow —
the result would depend on a container that nobody maintains. The dependency
chain is broken at its root, and repairing the upper link does not fix it.

Both components went dormant in the same month: September 2025. The portlet
ecosystem did not decay gradually around uPortal. Its two load-bearing pieces
stopped together.

## What this leaves

Keeping portlet support means keeping uPortal permanently on `javax.*`, on an
older Spring line, and on an unmaintained container — foregoing Jakarta EE,
current Spring, and current Java LTS, indefinitely and for every deployer.

That is not a version of uPortal worth maintaining. Removing portlet hosting is
what allows the rest of the platform to move at all, which is why it defines
uPortal 6 rather than being one item within it.

## What replaces portlets

Portlet functionality moves to Spring controllers plus web components served by
the portal. See [Web Components](./web-components.md).

This is a conversion, not a loss of capability, and it is incremental rather than
a cutover. NotificationPortlet is the established precedent: a single repository
serving a portlet, a web component and an API side by side, with the portal
choosing which one renders. Each portlet can be converted on its own schedule
while the portal still hosts the others.

## What deployers should do now

- **Build on uPortal 5.17.x.** It remains the supported line and continues to
  receive dependency and security maintenance.
- **Work done on 5.17.x carries forward.** Because conversion is per-portlet and
  incremental, current work is not invalidated by the move to 6.
- **Custom portlets will need conversion.** This is mechanical for
  presentation-layer portlets. Portlets with bespoke backend integrations need
  that integration re-pointed at a controller.

## Verification

The external claims on this page were checked against their sources on
2026-12-14:

| Claim | Source |
| --- | --- |
| Apache Portals retired September 2025, moved to the Attic November 2025 | `attic.apache.org/projects/portals.html` |
| Pluto is an Apache Portals subproject | same page, `pluto-*` mailing list archives |
| PortletMVC4Spring tops out at 5.3.4 on Maven Central | Maven Central search, group `com.liferay.portletmvc4spring` |
| `6.0.0-M1` is tagged and targets Jakarta EE 10 / Jakarta Portlet 4.0 / Spring 6 | `github.com/liferay/portletmvc4spring`, commit of 2025-09-24 |
| No PortletMVC4Spring commits since 2025-09-24 | same repository |
