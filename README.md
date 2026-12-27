# Saifullah Fayyaz

CS student at COMSATS Abbottabad. I build tools for making films with AI agents, and I fix bugs in Python libraries.

Most of my time goes into four connected projects:

- **[studio-chat](https://github.com/SaifullahFayyaz12300/studio-chat)** ([demo](https://saifullahfayyaz12300.github.io/studio-chat/)) — a chat studio where a small crew of named agents (Boss, Vision, Lens, Cut, Memory, Judge) plans a film together. Bring your own API key; it stays in your browser.
- **[reelcrew](https://github.com/SaifullahFayyaz12300/reelcrew)** — the render engine under it. HTML scenes in, MP4 out, with captions, audio tracks and scene checks.
- **[filmmaking-skills](https://github.com/SaifullahFayyaz12300/filmmaking-skills)** — 42 skills I wrote for AI assistants doing film work. The first one is about saving generation credits; the rest cover continuity, camera, lighting and editing.
- **[skillpack](https://github.com/SaifullahFayyaz12300/skillpack)** — packages and installs those skills. On PyPI as [`skill-pack`](https://pypi.org/project/skill-pack/).

## Open source

I'm working through Python libraries fixing small bugs properly: reproduce it on current main, write a test that fails, fix it, test passes. 56 pull requests sent so far, 6 merged.

Merged:

- **Pyro5** — [reject trailing garbage in IPv6 URIs](https://github.com/irmen/Pyro5/pull/123)
- **Pyro5** — [fix `URI.__hash__` for PYROMETA URIs](https://github.com/irmen/Pyro5/pull/122)
- **eyeD3** — [allow clearing BPM, play-count and URL tags with `None`](https://github.com/nicfit/eyeD3/pull/724)
- **whois** — [fix `extract_domain` for URLs with port, query, or fragment](https://github.com/richardpenman/whois/pull/329)
- **asyncssh** — [reject malformed absolute times in `parse_abs_time`](https://github.com/ronf/asyncssh/pull/872)
- **niworkflows** — [do not eat trailing g/z characters in `splitext`](https://github.com/nipreps/niworkflows/pull/1105)

<details>
<summary>In review (47)</summary>

- **eyeD3** — [Fix `signedInt162bytes` int16 range bounds](https://github.com/nicfit/eyeD3/pull/747)
- **synapse** — [Fix `uncnorm` mangling IPv6 literal hosts](https://github.com/vertexproject/synapse/pull/5166)
- **poco** — [Normalize the Compose project name so dotted directory names work](https://github.com/shiwaforce/poco/pull/94)
- **cadquery** — [Fix stale BiDict inverse entries on reassignment](https://github.com/CadQuery/cadquery/pull/2165)
- **mne-python** — [Fix `split_list` dropping the final piece when `idx=False`](https://github.com/mne-tools/mne-python/pull/14769)
- **ConfigSpace** — [Fix inverted `ForbiddenLessThanEqualsClause` array mask](https://github.com/automl/ConfigSpace/pull/449)
- **pymavlink** — [Return `None` for negative rotation ids](https://github.com/ArduPilot/pymavlink/pull/1401)
- **whois** — [Fix `extract_domain` for URLs with port, query, or fragment](https://github.com/richardpenman/whois/pull/329)
- **pika** — [Raise on multi-segment virtual-host paths instead of silently dropping them](https://github.com/pika/pika/pull/1985)
- **fqdn** — [Reject non-ASCII digits and long s in domain labels](https://github.com/ypcrts/fqdn/pull/60)
- **python-benedict** — [Fix `from_csv` crashing with `columns_row=False`](https://github.com/fabiocaccamo/python-benedict/pull/707)
- **pyotp** — [Raise ValueError for negative `valid_window`](https://github.com/pyauth/pyotp/pull/222)
- **xmltodict** — [Keep `xml:` prefix when writing XML back out](https://github.com/martinblech/xmltodict/pull/474)
- **python-semver** — [Reject invalid prerelease/build identifiers](https://github.com/python-semver/python-semver/pull/566)
- **inflect** — [Fix `present_participle` for vowel-final verbs](https://github.com/jaraco/inflect/pull/341)
- **python-benedict** — [Fix `from_ini` leaving `[DEFAULT]` values as raw strings](https://github.com/fabiocaccamo/python-benedict/pull/706)
- **python-benedict** — [Skip blank lines in `from_csv`](https://github.com/fabiocaccamo/python-benedict/pull/705)
- **python-benedict** — [Fix `from_query_string` deeply bracketed keys](https://github.com/fabiocaccamo/python-benedict/pull/704)
- **python-benedict** — [Fix `from_cli` rejecting `--key=value`](https://github.com/fabiocaccamo/python-benedict/pull/703)
- **inflection** — [Do not strip final *s* from *-ous* adjectives](https://github.com/jpvanhal/inflection/pull/97)
- **recurring-ical-events** — [Do not invent DTSTART for a DUE-only VTODO](https://github.com/PyCalendar/recurring-ical-events/pull/324)
- **h2** — [FlowControlError for empty DATA at negative window](https://github.com/python-hyper/h2/pull/1375)
- **drf-spectacular** — [Do not retain last view on `@extend_schema` class](https://github.com/tfranzel/drf-spectacular/pull/1571)
- **moto** — [SQS: expire earlier FIFO receipt handles](https://github.com/getmoto/moto/pull/10712)
- **moto** — [Route53: other-account zones + MaxItems pagination](https://github.com/getmoto/moto/pull/10707)
- **moto** — [S3: ListBuckets pagination with ContinuationToken](https://github.com/getmoto/moto/pull/10704)
- **moto** — [Cognito IDP: configurable issuer base URL](https://github.com/getmoto/moto/pull/10670)
- **PyJWT** — [Reject duplicate JSON member names](https://github.com/jpadilla/pyjwt/pull/1304)
- **asn1crypto** — [Recognize IANA OID for cms_algorithm_protection](https://github.com/wbond/asn1crypto/pull/320)
- **Dynaconf** — [Keep falsy Redis values on single-key refresh](https://github.com/dynaconf/dynaconf/pull/1491)
- **sorl-thumbnail** — [Flatten transparent JPEG thumbnails by default](https://github.com/mariocesar/sorl-thumbnail/pull/863)
- **eyeD3** — [Return frames from `getAllFrames()` in file order](https://github.com/nicfit/eyeD3/pull/726)
- **PyASN1** — [PyAsn1Error for excessive SEQUENCE components](https://github.com/pyasn1/pyasn1/pull/139)
- **Scapy** — [PNIO RPC: NDR length fields for stacked payload](https://github.com/secdev/scapy/pull/5342)
- **python-dateutil** — [Parse CJK date markers 年/月/日](https://github.com/dateutil/dateutil/pull/1701)
- **python-dateutil** — [ParserError for undecodable bytes](https://github.com/dateutil/dateutil/pull/1700)
- **Babel** — [Ignore placeholder Plural-Forms values](https://github.com/python-babel/babel/pull/1545)

</details>

## Stack

Python, JavaScript, pytest, FFmpeg, Git. Currently interested in deterministic code-rendered video and how far agent crews can be pushed before a human has to step in.
