# Djangonaut Space, Session 7

**Linda Angulo Lopez, 13 October 2026**

I am a Djangonaut in [Djangonaut Space](https://djangonaut.space/), Session 7, from 12 October to 6 December 2026. It is an eight-week group mentoring programme for people who want to contribute to [Django](https://www.djangoproject.com/). My team's project is **Accessibility / Django**, and I give it about 4 hours a weekend: since 23 October, weekends are the only time I really have for it.

This site shows what I plan to do, week by week. It is a plan, so it will change.

[![Rocky shore and the Indian Ocean on the KwaZulu-Natal South Coast. Opens my personal site](img/south-coast-sea.jpg){ style="width: 100%; aspect-ratio: 3 / 1; object-fit: cover; object-position: 45% 70%; border-radius: 12px;" }](https://lindangulopez.github.io/personal_knowledge_base/)
<small>Photo: the Indian Ocean at Margate, on the KwaZulu-Natal South Coast, by [Bernard Dupont](https://www.flickr.com/photos/65695019@N07/54280264565) (CC BY-SA 2.0), via Flickr.</small>

## Where I start from

I grew up on the Wild Coast in South Africa and trained as a botanist. I am a Full Stack GIS Developer, with more than 25 years of work across Europe and Africa in environmental governance, landscape ecology and research infrastructures, including national ecological restoration programmes in South Africa. More about me on [my personal site](https://lindangulopez.github.io/personal_knowledge_base/).

I now focus on the digital commons. Since September 2025 I have been a Partnerships Specialist at Software Heritage, where I work with universities, research organisations and Open Source Program Offices (OSPOs). In parallel, I take part in the Rewilding Academic Talent Program at Rewilding Portugal, with GIS and ecological connectivity analyses for landscape restoration.

Django is new to me. I use Python every day, and my Django experience so far is the contributing tutorial and one practice patch.

[![Sandstone boulders and birches in the forest of Fontainebleau. Opens my personal site](img/fontainebleau-forest.jpg){ style="width: 100%; aspect-ratio: 3 / 1; object-fit: cover; object-position: 50% 50%; border-radius: 12px;" }](https://lindangulopez.github.io/personal_knowledge_base/)
<small>Photo: the forest of Fontainebleau by [Thesupermat](https://commons.wikimedia.org/wiki/File:Rochers_en_for%C3%AAt_de_Fontainebleau11.JPG) (CC BY-SA 3.0), via Wikimedia Commons.</small>

## What I want from the eight weeks

(i) To read Django's internals with some comfort, starting with the ORM.

(ii) To make one real contribution: a reproduction, a review, a test, or a fix.

(iii) To learn how a large open source community reviews work and welcomes new contributors.

[![Plains zebras grazing in the bushveld of Pilanesberg National Park. Opens my personal site](img/savanna-zebras.jpg){ style="width: 100%; aspect-ratio: 3 / 1; object-fit: cover; object-position: 70% 60%; border-radius: 12px;" }](https://lindangulopez.github.io/personal_knowledge_base/)
<small>Photo: zebras in Pilanesberg National Park by [South African Tourism](https://www.flickr.com/photos/25779097@N08/6253262246) (CC BY 2.0), via Flickr.</small>

## Three phases, tutorials first

| Phase | When | What |
| --- | --- | --- |
| **1. Tutorials** | Weekends, 24 Oct to 22 Nov | The official Django tutorial, parts 1 to 8, then four ORM topic guides. See [Tutorials](tutorials.md). |
| **2. Follow** | From week 1, alongside | I read ORM tickets and pull requests as they move, without commenting. See [ORM watchlist](orm-watchlist.md). |
| **3. Contribute** | Weekends, 21 Nov to 6 Dec | Follow-up on my pull request #2924, three small pull requests for issue #2929, then a blog post. |
| **4. After the session: GeoDjango** | Weekends, 19 Dec 2026 to 23 Jan 2027 | Django with PostgreSQL, PostGIS and QGIS, on a small register of trees in the Forest of Fontainebleau. See [GeoDjango track](geodjango-track.md). |

The plan was to contribute only after phase 1, but issue #2904 was assigned to me in week 1 and went first. The weekend-by-weekend table is on [Learning path](learning-path.md).

## Two tracks for the contribution

**ORM.** Ticket [#37416](https://code.djangoproject.com/ticket/37416), "Migrations are not recorded atomically". The aim is a reproduction, a review and a regression test, in that order. See [ORM track](orm-track.md).

**Accessibility.** Small tickets in the Django admin and the accessibility audit of Django's ticket tracker. This is my team's project. See [Accessibility track](accessibility-track.md).

The choice between the two is open with my Navigator. Both stay on this site until it is made.

[![The Eiffel Tower and the Seine, Paris. Opens my personal site](img/paris.jpg){ style="width: 100%; aspect-ratio: 3 / 1; object-fit: cover; object-position: 50% 50%; border-radius: 12px;" }](https://lindangulopez.github.io/personal_knowledge_base/)
<small>Photo: Paris by [Yann Caradec](https://commons.wikimedia.org/wiki/File:La_Tour_Eiffel_vue_de_la_Tour_Saint-Jacques,_Paris_ao%C3%BBt_2014_(2).jpg) (CC BY-SA 2.0), via Wikimedia Commons.</small>

## Status

- 12 December 2026: the #2904 fix is **live**. The [contact form](https://www.djangoproject.com/contact/foundation/) now has an e-mail input, and both fields have their `autocomplete` value. [Pull request #2977](https://github.com/django/djangoproject.com/pull/2977) (issue #2929, part 1) is still open: Kanishk approved it on 22 November, and it waits for a maintainer with write access. I [commented today](https://github.com/django/djangoproject.com/pull/2977#issuecomment-7649577224) to say it is ready. Part 2, the `CONTRIBUTING.md` outline, has no answer yet, and part 3, `codemeta.json`, waits until #2977 is merged. See [Accessibility track](accessibility-track.md#update-12-december-2026-ready-for-a-maintainer).
- 22 November 2026: issue #2929, parts 1 and 2. Part 1 is [pull request #2977](https://github.com/django/djangoproject.com/pull/2977), which adds the licence and project URLs to `pyproject.toml`. All checks passed and I asked for a review. Part 2 is the [`CONTRIBUTING.md` outline](https://github.com/django/djangoproject.com/issues/2929#issuecomment-7078365942), posted on the issue for Kanishk to answer. Part 3, `codemeta.json`, waits until #2977 is merged, as Kanishk suggested: most of its fields come from those `pyproject.toml` lines, so a change in review would otherwise mean fixing two pull requests. The draft is ready on [Accessibility track](accessibility-track.md#plan-19-november-2026-follow-2904-do-2929). The #2904 fix is merged but not live yet: on 22 November the contact form still had the old inputs. See [Accessibility track](accessibility-track.md#update-19-november-2026-merged). In the afternoon GitHub sent three "failed" alerts for #2924: old runs from 23 October, never approved and closed a month later. Nothing is broken; the same page explains them.
- 19 November 2026: [pull request #2924](https://github.com/django/djangoproject.com/pull/2924) is **merged**. Sarah Abderemane approved and merged it, as commit [95960825](https://github.com/django/djangoproject.com/commit/95960825c3838b55938ecd6122cf018200a71595), and [issue #2904](https://github.com/django/djangoproject.com/issues/2904) closed with it. My first merged pull request of the session: the contact form's E-mail field now uses an e-mail input, and both fields declare their purpose with `autocomplete`. It goes live with the site's next deployment. See [Accessibility track](accessibility-track.md#update-19-november-2026-merged).
- 19 November 2026: Kanishk answered [issue #2929](https://github.com/django/djangoproject.com/issues/2929): three small pull requests instead of one, starting with the licence and project URLs in `pyproject.toml`, then an outline of `CONTRIBUTING.md`, then `codemeta.json`. I start on 21–22 November. [Pull request #2924](https://github.com/django/djangoproject.com/pull/2924) for #2904 still waits for a maintainer; one short comment on 28–29 November if nothing has moved. See [Accessibility track](accessibility-track.md#plan-19-november-2026-follow-2904-do-2929).
- 12 November 2026: new guide, [PR #21173, `ForeignObject` and `on_delete`](reading-list/guide-21173.md). Tests on Django's main branch, run with Claude's help, show that `SET_NULL`, `SET_DEFAULT` and `SET()` raise a `FieldError` with a `ForeignObject`, and that the `DB_*` options do nothing, where the new docs say it "behaves the same as `ForeignKey.on_delete`". The guide is my learning path to understand why, before I say anything on the pull request.
- 4 November 2026: I removed the test from [pull request #2924](https://github.com/django/djangoproject.com/pull/2924), as the maintainer's question suggested. The pull request now changes only the two widgets in `contact/forms.py`. It's amended and force-pushed with no co-author line, and it waits for a maintainer to merge. See [Accessibility track](accessibility-track.md#update-4-november-2026-test-removed).
- 30 October 2026: a maintainer asked whether the test in [pull request #2924](https://github.com/django/djangoproject.com/pull/2924) is needed, since the form change is declarative. I asked him to choose: remove it, or narrow it to the input type and the two `autocomplete` values. Kanishk's approval of 26 October is read-only, so the merge waits for a maintainer. See [Accessibility track](accessibility-track.md#update-30-october-2026-a-maintainer-asks-about-the-test).
- 25 October 2026: [ticket #36510](https://code.djangoproject.com/ticket/36510) (admin pagination heading) is now owned by another Djangonaut. I stepped back and offered to review their pull request and test it with a screen reader. See [Accessibility track](accessibility-track.md#update-25-october-2026-ticket-36510-handed-over-i-will-review-it).
- 24 October 2026: first review on [pull request #2924](https://github.com/django/djangoproject.com/pull/2924). Kanishk asked me to remove the AI co-author line from the commit message. Done the same day: commit amended and force-pushed, code unchanged, waiting for a new review. See [Accessibility track](accessibility-track.md#update-24-october-2026-first-review).
- 23 October 2026: [pull request #2924](https://github.com/django/djangoproject.com/pull/2924) opened for #2904, with a test that failed before the fix and passes after it. See [Accessibility track](accessibility-track.md#update-23-october-2026-fixed-on-a-branch-pull-request-next). Learning path reset to weekends only, tutorials from 24 October. See [Learning path](learning-path.md).
- 15 October 2026: first accessibility issue assigned to me, [djangoproject.com #2904](https://github.com/django/djangoproject.com/issues/2904), the contact form's e-mail field. See [Accessibility track](accessibility-track.md).
- 13 October 2026: week 1. Plan published. Tutorial part 1 not started.

How do you learn a codebase of this size: from the tutorial outwards, or from one bug inwards?
