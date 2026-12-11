<div class="frontmatter" markdown="1">

Before the<br>
FEDERAL COMMUNICATIONS COMMISSION<br>
Washington, DC 20554

<table>
<tr><td>In the Matter of</td><td>)</td></tr>
<tr><td></td><td>)</td></tr>
<tr><td>Amendment of Part 97 of the Commission's Rules to Modernize Amateur Station Identification for Digital Modes and Brief Control Signaling</td><td>) RM-____<br>)<br>)</td></tr>
<tr><td></td><td>)</td></tr>
</table>

## PETITION FOR RULEMAKING

To: The Secretary, Federal Communications Commission<br>
Via: Office of the Secretary / ECFS

---

**Petitioner:** Reid Crowe, a United States federally licensed amateur radio operator (N0RC, Amateur Extra Class), respectfully petitions the Federal Communications Commission ("Commission" or "FCC"), pursuant to 5&nbsp;U.S.C.&nbsp;§&nbsp;553(e) and 47&nbsp;C.F.R.&nbsp;§&nbsp;1.401, to amend 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119 to modernize amateur station identification across digital voice and data modes and to establish a narrow, conditioned exception for brief machine-to-machine control, registration, affiliation, and link-establishment signaling.

---

## Table of Contents

<div class="toc">
<div class="toc-entry"><span>I. Introduction and Summary of the Argument</span><span class="dots"></span><a class="pagenum" href="#i-introduction-and-summary-of-the-argument"></a></div>
<div class="toc-entry"><span>II. Statement of Interest of Petitioner</span><span class="dots"></span><a class="pagenum" href="#ii-statement-of-interest-of-petitioner"></a></div>
<div class="toc-entry"><span>III. Background: Current Section 97.119 and Commission Precedent</span><span class="dots"></span><a class="pagenum" href="#iii-background-current-section-97119-and-commission-precedent"></a></div>
<div class="toc-entry toc-sub"><span>A. The Textual Structure of Sections 97.119, 97.309, and 97.215</span><span class="dots"></span><a class="pagenum" href="#a-the-textual-structure-of-sections-97119-97309-and-97215"></a></div>
<div class="toc-entry toc-sub"><span>B. Prior Commission Orders and Pending Proceedings Addressing Section 97.119 and Digital Transparency</span><span class="dots"></span><a class="pagenum" href="#b-prior-commission-orders-and-pending-proceedings-addressing-section-97119-and-digital-transparency"></a></div>
<div class="toc-entry"><span>IV. Digital Voice and Data Protocols Already Provide Reliable, Openly Decodable Station Identification</span><span class="dots"></span><a class="pagenum" href="#iv-digital-voice-and-data-protocols-already-provide-reliable-openly-decodable-station-identification"></a></div>
<div class="toc-entry"><span>V. Brief Control, Registration, Affiliation, and Link-Establishment Bursts Require a Narrow Exception</span><span class="dots"></span><a class="pagenum" href="#v-brief-control-registration-affiliation-and-link-establishment-bursts-require-a-narrow-exception"></a></div>
<div class="toc-entry"><span>VI. The Proposed Rule Preserves Self-Policing, Repeater Coordination, and Cooperative Spectrum Sharing</span><span class="dots"></span><a class="pagenum" href="#vi-the-proposed-rule-preserves-self-policing-repeater-coordination-and-cooperative-spectrum-sharing"></a></div>
<div class="toc-entry"><span>VII. Proposed Rule Text</span><span class="dots"></span><a class="pagenum" href="#vii-proposed-rule-text"></a></div>
<div class="toc-entry"><span>VIII. Conclusion</span><span class="dots"></span><a class="pagenum" href="#viii-conclusion"></a></div>
</div>

</div>

## I. Introduction and Summary of the Argument

1\. Station identification in the Amateur Radio Service rests on a settled regulatory foundation: amateur transmissions must clearly make the source of each transmission known to receiving stations so the amateur community can self-regulate and enforce Part&nbsp;97 without frequency-by-frequency station assignments.[^1] Section&nbsp;97.119(a) of the Commission's rules (47&nbsp;C.F.R.&nbsp;§&nbsp;97.119(a)) implements that principle by requiring each amateur station—other than a space station or a telecommand station controlling a space station—to transmit its assigned call sign on its transmitting channel at the end of each communication and at least every 10&nbsp;minutes during a communication.

2\. While that timing rule works well and should remain unchanged, the technical methods permitted by 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119(b) and the absolute bar on un-identified signaling bursts in §&nbsp;97.119(a) have not kept pace with digital radio engineering. Section&nbsp;97.119(b)(3) authorizes digital station identification *only* "by a RTTY emission using a specified digital code when all or part of the communications are transmitted by a RTTY or data emission." Literally read, that language covers only narrow-band direct-printing telegraphy ("RTTY") using the legacy codes specified in 47&nbsp;C.F.R.&nbsp;§&nbsp;97.309(a)—Baudot, AMTOR, and ASCII[^2]—leaving two pervasive categories of modern amateur operation in regulatory uncertainty: (1) digital *phone* (voice) transmissions relying on embedded digital call-sign headers or in-band data aliases in lieu of spoken English identification, as well as modern compressed data modes that embed the station's full call sign in publicly documented, unencrypted digital protocol fields rather than in an RTTY emission using Baudot, AMTOR, or ASCII; and (2) unmodified commercial and open-standard subscriber radios that must transmit brief automated control, registration, affiliation, or link-establishment bursts whose standardized air-interface packets contain no call-sign field.

3\. First, Petitioner asks the Commission to amend 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119(b)(3) to confirm and codify that any digital voice or data emission using a publicly documented, unencrypted digital protocol that permits third-party decoding satisfies station identification when it transmits the station's complete assigned call sign (with any required indicator under §§&nbsp;97.119(c)–(g)) at least once during each communication and at least every 10&nbsp;minutes. That alignment reconciles §&nbsp;97.119(b)(3) with §&nbsp;97.309(a)(4), the Commission's data-modernization order in WT&nbsp;Docket&nbsp;No.&nbsp;16-239,[^3] and established practice across ETSI DMR Talker Alias, unencrypted TIA-102 Project&nbsp;25 ("P25") Over-the-Air Alias, NXDN Slow Associated Control Channel ("SACCH") Unit Alias, JARL D-STAR headers, Yaesu System Fusion C4FM Call Sign Data, M17 Link Setup Frames, FreeDV Varicode text, and WSJT-X FT8/FT4 compressed call-sign payloads.

4\. Second, Petitioner asks the Commission to adopt a narrow, telecommand-style exception in proposed 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119(h) (with conforming edits to §&nbsp;97.119(a)) permitting brief digital control bursts without an embedded call sign solely for automated system control, registration, affiliation, polling, acknowledgment, or link-establishment signaling where the standardized protocol frame lacks a call-sign field or precedes traffic-channel establishment. Standardized trunked radio control channels—DMR Tier&nbsp;III (27.5&nbsp;ms active bursts), P25 Trunked Inbound Signaling Packets (32.92&nbsp;ms bursts in 37.5–45&nbsp;ms slots), and NXDN Type-C/Type-D Common Access Channel frames (40–80&nbsp;ms)—as well as conventional repeater wake-up/polling bursts, digital roaming registrations, and automated HF link-establishment handshakes cannot carry an ASCII call sign in a single control slot or prior to link setup. Conditioning this exception on open, unencrypted protocols, repeater coordination (§&nbsp;97.205(c)) or Listen-Before-Talk ("LBT") channel-sharing discipline (§&nbsp;97.101(b), (d)), unique Unit-ID controller logging on repeater/trunked systems, and full §&nbsp;97.119 call-sign identification on all subsequent traffic-channel transmissions preserves amateur self-policing while eliminating an unintended barrier to modern digital infrastructure.

## II. Statement of Interest of Petitioner

5\. Petitioner holds an Amateur Extra Class operator and station license (N0RC) and actively experiments with digital voice, trunked radio, and weak-signal digital data modes across HF, VHF, and UHF amateur bands. Petitioner also holds a Master of Science degree in Electrical Engineering and an FCC General Radiotelephone Operator License ("GROL") with Ship Radar Endorsement under 47&nbsp;C.F.R.&nbsp;Part&nbsp;13, providing technical familiarity with radio-frequency modulation, commercial land mobile radio signaling, and Part&nbsp;97 compliance—while Petitioner's affected interest for purposes of 47&nbsp;C.F.R.&nbsp;§&nbsp;1.401(c) rests on Petitioner's Part&nbsp;97 amateur station and operator authorization (N0RC) rather than Part&nbsp;13 commercial credentials. As an amateur licensee operating digital voice and data equipment subject to 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119, Petitioner is directly constrained by §&nbsp;97.119(b)(3)'s limitation to RTTY emissions using specified legacy codes (Baudot, AMTOR, and ASCII) rather than modern digital voice and data protocols, as well as by §&nbsp;97.119(a)'s lack of any exception for brief trunked registration, affiliation, and link-establishment control bursts transmitted by standard-compliant commercial and amateur hardware. Adopting the requested rule amendments would give Petitioner and all U.S. amateur licensees clear regulatory certainty to deploy and operate open digital voice, data, and trunked amateur systems in full compliance with Part&nbsp;97.

## III. Background: Current Section 97.119 and Commission Precedent

### A. The Textual Structure of Sections 97.119, 97.309, and 97.215

6\. Under 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119(a), each amateur station, "except a space station or telecommand station," must transmit its assigned call sign on its transmitting channel at the end of each communication and at least every 10&nbsp;minutes during a communication, and "[n]o station may transmit unidentified communications or signals." Section&nbsp;97.3(a)(45) defines "telecommand station" narrowly as "[a]n amateur station that transmits communications to initiate, modify or terminate functions of a space station."[^4] Separately, 47&nbsp;C.F.R.&nbsp;§&nbsp;97.215 excuses stations transmitting telecommand signals to model craft from on-air station identification, provided transmitter power does not exceed 1&nbsp;watt and the transmitter bears a physical identification label. No analogous provision exists for brief terrestrial digital control, registration, affiliation, or link-establishment bursts.

7\. Section&nbsp;97.119(b)(1)–(4) then specifies exactly four permitted methods for transmitting the call sign: (1) CW emission (at most 20&nbsp;words per minute if automatically keyed solely for identification); (2) phone emission in the English language; (3) "a RTTY emission using a specified digital code when all or part of the communications are transmitted by a RTTY or data emission"; and (4) an image emission conforming to 47&nbsp;C.F.R.&nbsp;§&nbsp;73.682(a) when communicating in that image emission. Part&nbsp;97 defines "RTTY" as narrow-band direct-printing telegraphy emissions (`A1B` through `R1B`, and `J2B`), whereas digital speech communications fall under "Phone" (`F7E`, `FXE`, `J2E`, etc.), and telemetry, telecommand, and computer communications fall under "Data" (`A1D` through `R1D`, `J2D`, and narrowband `J2C`/`F1C`/`F2C` below 30&nbsp;MHz).[^5] Speaking the call sign aloud in English over a digital voice channel already satisfies §&nbsp;97.119(b)(2) because digital speech is a "phone" emission. By contrast, embedded digital call-sign headers and in-band data aliases transmitted inside digital voice protocols are non-speech metadata rather than spoken English, and therefore fall outside paragraph&nbsp;(b)(2) when relied upon in lieu of spoken identification.

8\. The phrase "specified digital code" in §&nbsp;97.119(b)(3) cross-references 47&nbsp;C.F.R.&nbsp;§&nbsp;97.309(a), which lists three legacy character encodings—(1) 5-unit Baudot (ITU-T Rec.&nbsp;F.1, Div.&nbsp;C), (2) 7-unit AMTOR (ITU-R Recs.&nbsp;M.476-5 and M.625-3), and (3) 7-unit ASCII (ITU-T Rec.&nbsp;T.50)—and adds in §&nbsp;97.309(a)(4) that an amateur station transmitting a RTTY or data emission "using a digital code specified in this paragraph may use any technique whose technical characteristics have been documented publicly, such as CLOVER, G-TOR, or PacTOR, for the purpose of facilitating communications."[^2] By its literal terms, §&nbsp;97.119(b)(3) neither reaches digital *phone* emissions nor expressly encompasses modern data protocols that encode call signs into compressed binary bit-fields rather than raw Baudot, AMTOR, or ASCII over RTTY.

### B. Prior Commission Orders and Pending Proceedings Addressing Section 97.119 and Digital Transparency

9\. Petitioner has searched the Commission's Electronic Comment Filing System ("ECFS") and published orders to ensure every relevant precedent and pending proposal is addressed candidly. Petitioner is aware of no judicial decision addressing amateur digital station identification or brief control-channel bursts; the governing authority consists of the Commission's rules and Bureau/Commission orders discussed below.

10\. First, the Commission and the Wireless Telecommunications Bureau ("WTB") have repeatedly denied proposals to alter §&nbsp;97.119(a)'s 10-minute / end-of-communication timing rule or to decouple call signs from the transmitting station. In 2007, WTB dismissed Murray Green's petition (RM-11346) to lengthen the identification interval to 30&nbsp;minutes and Glen&nbsp;E. Zook's petition (RM-11347) to mandate beginning-of-transmission identification and restore a pre-1980s three-minute exception, holding that the existing 10-minute / end-of-communication rule properly balances operational flexibility with the amateur service's hallmark of "self-policing."[^1] WTB subsequently dismissed or denied Zook's repetitive 2009, 2010, and 2011 filings seeking the same three-minute exception.[^6] Similarly, in 2019, WTB denied Robert&nbsp;A. Dukish's petition (RM-11826) proposing that a single net-control station transmit call signs on behalf of participating emergency-net stations, explaining that "[s]eparating the call sign from each transmission would defeat this purpose" of making each transmitting station's identity clearly known to receiving listeners.[^7]

11\. This Petition leaves §&nbsp;97.119(a)'s 10-minute and end-of-communication intervals completely untouched and rejects proxy identification on traffic channels. Under Petitioner's proposal, every station conducting voice or data communications continues to transmit its own assigned call sign over the air on its own transmitting channel at the end of every communication and at least every 10&nbsp;minutes. The narrow exception in proposed §&nbsp;97.119(h) applies *only* to brief machine-to-machine control bursts whose standardized air-interface packets lack an alphanumeric call-sign field or that precede traffic-channel establishment, conditioned on unique Unit-ID controller traceability and full on-channel call-sign identification on all subsequent traffic transmissions.

12\. Second, in 2013, WTB dismissed Don Rolph's petition (RM-11699) to permit encrypted emergency communications under 47&nbsp;C.F.R.&nbsp;§&nbsp;97.113(a)(4), emphasizing that "[t]o ensure that the amateur service remains a non-commercial service and self-regulates, amateur stations must be capable of understanding the communications of other amateur stations."[^8] Relatedly, Ron Kolarik's pending 2018 petition (RM-11831) raised concerns that modern digital modes (citing FT8 as an example) cannot be decoded over the air unless their protocol specifications and call-sign encodings are openly documented and freely decodable by third parties.[^9] Petitioner agrees with the transparency principle articulated in *Don Rolph* and *Kolarik*. Proposed §&nbsp;97.119(b)(3) therefore applies *only* to open, publicly documented, unencrypted protocols whose technical characteristics permit third-party decoding, and expressly excludes encrypted or proprietary-scrambled aliases.

13\. Third, Petitioner notes and distinguishes a pending 2024 rulemaking submission by Chris Andrist, Scott Saunders, and the Utah Digital Repeater Network ("UtahDRN") in INBOX-1.401, which proposed adding §&nbsp;97.119(b)(5) to allow a data emission to identify solely via a numeric "RADIO ID" published in an online database.[^10] Relying exclusively on an off-air internet lookup in place of over-the-air call-sign transmission raises valid self-policing concerns—especially when internet connectivity is unavailable during disaster relief or when a third-party listener monitors RF off-grid—and sits in tension with *Dukish* and *Don Rolph*. Petitioner's proposal avoids that flaw entirely: on traffic channels, the station's *actual FCC-assigned call sign* must be transmitted over the air; numeric Unit IDs are relied upon solely inside brief control bursts whose standardized protocol frames lack a call-sign field, backed by controller logging and full over-the-air call-sign transmission on the resulting traffic channel.

14\. Finally, recent Commission action and record filings in WT&nbsp;Docket&nbsp;No.&nbsp;16-239 and GN&nbsp;Docket&nbsp;No.&nbsp;25-133 (*Delete, Delete, Delete*) show strong momentum toward replacing legacy digital technical constraints with technology-neutral transparency rules. In its November 2023 Report and Order in WT&nbsp;Docket&nbsp;No.&nbsp;16-239, the Commission eliminated obsolete HF symbol-rate limits in favor of a 2.8&nbsp;kHz bandwidth cap to "provide amateur service licensees the flexibility to use modern digital emissions," while reaffirming §§&nbsp;97.101(b) and 97.113.[^3] In GN&nbsp;Docket&nbsp;No.&nbsp;25-133, ARRL urged the Commission to delete §&nbsp;97.309(a)(1)–(3)'s outdated specified-code limitations so amateurs may use any publicly documented, unencrypted digital code "readily receivable by others reasonably skilled in the art," and specifically noted that §§&nbsp;97.305, 97.307, and 97.119(b) should be reworked because modern digital transmissions carry voice, data, or both (citing FreeDV as an example).[^11] Another commenter in GN&nbsp;Docket&nbsp;No.&nbsp;25-133 proposed deleting §&nbsp;97.119(b)(1)–(4) altogether.[^12] Rather than deleting §&nbsp;97.119(b)'s familiar CW, English-phone, and analog-image methods, Petitioner proposes a surgical update that preserves paragraphs (b)(1), (b)(2), and (b)(4) intact while modernizing (b)(3) and adding (h).

## IV. Digital Voice and Data Protocols Already Provide Reliable, Openly Decodable Station Identification

15\. Across amateur HF, VHF, UHF, and SHF bands, modern digital voice and data protocols transmit the operator's assigned call sign natively inside structured, publicly documented digital protocol fields—frequently reinforced by forward error correction or checksums. Far from obscuring station identity, machine-decodable call-sign headers and aliases offer *higher* identification reliability than rapid spoken voice, hand-keyed Morse code, or unframed Baudot RTTY: any receiving transceiver, software-defined radio, or open-source decoder displays the exact alphanumeric call sign on screen deterministically.

16\. Table&nbsp;1 summarizes how major open and standardized digital voice, digital data, and trunked/control signaling systems currently handle station identification and brief control bursts, and identifies the specific textual friction under current §&nbsp;97.119.

<div class="landscape-table" markdown="1">

**Table 1. Representative Digital Voice, Data, and Control-Burst Protocols Under Current 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119**

| Protocol / Standard | Primary Emission Class | On-Air Call-Sign Mechanism &amp; Framing | Brief Control / Registration Burst | Current §&nbsp;97.119 Friction |
|---|---|---|---|---|
| **DMR** (ETSI TS&nbsp;102&nbsp;361-1, -2, -4) | Phone / Data (`FXE` / `FXD`) | **Talker Alias** via Full LC header &amp; up to 3 block PDUs (up to 31 code units: 7-bit ASCII, ISO&nbsp;8-bit, UTF-8, or UTF-16BE); 5-bit embedded checksum or Reed-Solomon (12,9) FEC.[^13] | Tier&nbsp;III CSBK (e.g., `C_RAND` registration / call request): **27.5&nbsp;ms** active burst in 30&nbsp;ms slot; 64-bit payload + 16-bit CRC-CCITT; carries 24-bit Unit ID, no call-sign field.[^14] | Digital voice is Phone, not RTTY; Talker Alias uses Full LC PDUs rather than RTTY Baudot/ASCII; Tier&nbsp;III inbound CSBK cannot carry a call sign. |
| **Project 25 (P25)** (TIA-102 suite) | Phone / Data (`F7E` / `F1D`) | Unencrypted, unobfuscated **Over-the-Air Alias** / Link Control / MAC signaling with CRC-16 (encrypted or unpublished vendor-ciphered aliases—such as Motorola `MFID 0x90` substitution-obfuscated aliases—remain excluded under §&nbsp;97.113(a)(4)).[^15] | Trunked **Inbound Signaling Packet (ISP)** TSBK: **32.92&nbsp;ms** data burst in 37.5&nbsp;ms or 45.0&nbsp;ms Slotted ALOHA window; carries 24-bit Radio ID, no call-sign field.[^16] | Digital voice is Phone, not RTTY; unmodified trunked P25 radios emit sub-50&nbsp;ms control bursts on power-on, affiliation, and call setup without call signs. |
| **NXDN / IDAS** (NXDN TS&nbsp;1-A) | Phone / Data (`F1E` / `F1D`) | **SACCH** Over-the-Air Aliasing (layer-3 unit/caller alias during voice traffic).[^17] | Type-C/D **CAC** frame: **80&nbsp;ms** (4800&nbsp;bps, 6.25&nbsp;kHz) or **40&nbsp;ms** (9600&nbsp;bps, 12.5&nbsp;kHz); carries numeric unit ID, no call-sign field.[^17] | Digital voice is Phone, not RTTY; inbound CAC registration and call-request bursts fall outside §&nbsp;97.119(a)'s space-only telecommand exemption. |
| **D-STAR / System Fusion / M17** | Phone / Data (`F7E` / `F7W`) | D-STAR 8-byte ASCII `MYCALL` header; YSF C4FM Call Sign Data (`CSD`); **M17** 48-bit base-40 `SRC` field in Link Setup Frame / LICH protected by CRC-16 (`0x5935`).[^18] | Conventional digital repeater wake-up, repeater-access polling, or reverse-channel ACK bursts prior to voice/data traffic. | All are digital Phone or mixed Phone/Data rather than RTTY; M17 uses 40-character base-40 call-sign packing rather than Baudot/AMTOR/ASCII. |
| **FreeDV** (HF Digital Voice) | Phone / Data (`J2E` / `J2D`) | Codec&nbsp;2 speech plus auxiliary **Varicode** call-sign text channel and end-of-over packet.[^19] | Optional brief digital link/tuning probes before voice establishment. | Classified as digital Phone / mixed voice-data (§&nbsp;97.119(b)(3) covers only RTTY/data; ARRL flagged confusion in GN&nbsp;25-133).[^11] |
| **FT8 / FT4** (WSJT-X) | Data (`J2D`) | 77-bit structured payload using compressed **28-bit (`c28`) call-sign encoding**, **14-bit CRC**, and LDPC(174,91) FEC.[^20] | Brief automated ARQ/link-establishment probe or ACK bursts in companion HF data suites (e.g., VARA/ARDOP handshakes preceding session ID). | Uses compressed 28-bit integer call-sign encoding over 8-GFSK (`J2D`), not Baudot, AMTOR, or ASCII over narrow-band direct-printing RTTY. |

</div>

17\. Two concrete examples illustrate why updating §&nbsp;97.119(b)(3) is overdue. First, ETSI TS&nbsp;102&nbsp;361-2 defines the DMR Inband Talker Alias service, allowing a transmitting station to embed up to 31&nbsp;code units (in 7-bit ASCII, ISO&nbsp;8-bit, UTF-8, or UTF-16BE) across a Talker Alias Header Link Control ("LC") PDU and up to three Talker Alias Block LC PDUs within the voice superframe, protected by Reed-Solomon&nbsp;(12,9) forward error correction on headers/terminators and a 5-bit checksum on embedded signaling.[^13] Because ETSI TS&nbsp;102&nbsp;361-1 and -2 are freely downloadable, unencrypted international standards, any amateur or FCC monitor using open-source software (such as SDR#, DSD+, or MMDVM-based decoders) can extract the transmitting station's call sign automatically. While speaking the call sign aloud in English over DMR already complies with §&nbsp;97.119(b)(2), DMR Talker Alias itself is non-speech Link Control data rather than spoken voice—so an operator relying on Talker Alias in lieu of spoken identification cannot rely on paragraph&nbsp;(b)(2), and paragraph&nbsp;(b)(3) does not literally cover it either, both because DMR voice is a *phone* emission (`FXE`/`F7E`) rather than RTTY and because Talker Alias uses Full Link Control PDUs (with 7-bit ASCII, ISO&nbsp;8-bit, UTF-8, or UTF-16BE payloads) rather than a specified RTTY code under §&nbsp;97.309(a). The same holds for unencrypted, unobfuscated P25 Link Control or Over-the-Air Alias extensions, NXDN SACCH Unit Alias, D-STAR's 8-byte `MYCALL` header, Yaesu System Fusion's CSD stream, FreeDV's Varicode call-sign channel, and M17's 48-bit base-40 `SRC` field protected by a 16-bit CRC (`0x5935`).[^18]

18\. Second, on HF, FT8 and FT4 have become the most widely used amateur digital modes worldwide, yet neither transmits raw Baudot, AMTOR, or ASCII characters over an RTTY emission. As documented by FT8's creators in *QEX*, every FT8/FT4 frame encodes standard call signs into compact **28-bit integers (`c28`)** inside a 77-bit structured payload, appends a **14-bit CRC**, and applies an **LDPC(174,91)** forward-error-correcting code.[^20] That design transmits both stations' call signs accurately at -21&nbsp;dB SNR in 50&nbsp;Hz of spectrum. Revising §&nbsp;97.119(b)(3) to recognize *any* digital phone or data emission using a publicly documented, unencrypted protocol that permits third-party decoding aligns Part&nbsp;97's text with reality and removes any basis for arguing that FT8, M17, FreeDV, DMR Talker Alias, unencrypted P25 Over-the-Air Alias, or NXDN Unit Alias—none of which rely on RTTY Baudot, AMTOR, or ASCII—require redundant CW or spoken-English call-sign overlays.

19\. Importantly, the proposed rule preserves the anti-obscurity safeguard of 47&nbsp;C.F.R.&nbsp;§&nbsp;97.113(a)(4) and *Don Rolph*. Some commercial LMR implementations apply encryption or unpublished vendor obfuscation to alias payloads—for example, Motorola's ASTRO&nbsp;25 P25 Over-the-Air Alias (`MFID 0x90`) passes UTF-16BE alias characters through an unpublished length-seeded byte-substitution routine (which third-party developers had to reverse-engineer and publish in open-source decoders),[^15] and DMR's Link Control `Protect Flag` (`PF`) permits downstream vendor protection of Talker Alias blocks.[^13] Under Petitioner's proposed text, encrypted, `PF`-protected, or unpublished substitution-ciphered aliases do **not** qualify for station identification—even where enthusiasts have reverse-engineered a fixed vendor obfuscation routine online—because the protocol standard itself must be unencrypted and publicly documented so third parties can decode the call sign directly over the air without cryptanalysis.

## V. Brief Control, Registration, Affiliation, and Link-Establishment Bursts Require a Narrow Exception

20\. Modern digital radio networks also depend on brief, automated control-plane handshakes that cannot be modified by end users—and whose fixed bit layouts allocate no field for an alphanumeric call sign—because they are standardized in commercial Part&nbsp;90 / international land mobile radio ("LMR") and digital communications specifications:

<div class="sublist" markdown="1">

a. **DMR Tier&nbsp;III Trunking (ETSI TS&nbsp;102&nbsp;361-1 &amp; -4).** Each TDMA timeslot lasts 30&nbsp;ms, with an active 264-bit RF burst of **27.5&nbsp;ms** (followed by 2.5&nbsp;ms of guard/ramp time).[^13] A Control Signalling Block ("CSBK") PDU contains 96&nbsp;coded payload bits—64&nbsp;bits of data, 16&nbsp;bits of opcode/feature/flag overhead, and a 16-bit CRC-CCITT.[^13] On a Tier&nbsp;III Trunked Site Control Channel ("TSCC"), inbound random-access requests (`C_RAND`) for registration, talkgroup affiliation, and call setup allocate 24&nbsp;bits to the requesting radio's `Source_address`, 24&nbsp;bits to `Target_address` or `C_SYSCode`, and 16&nbsp;bits to service/registration flags.[^14] Zero bits remain for a character-encoded call sign.

b. **P25 Phase&nbsp;I / Phase&nbsp;II Trunking (TIA-102).** Subscriber units access the inbound trunked control channel via Slotted ALOHA synchronized to 7.5&nbsp;ms status-symbol microslots, transmitting single-block Trunking Signaling Block ("TSBK") Inbound Signaling Packets lasting **32.92&nbsp;ms** of data within a **37.5&nbsp;ms** or **45.0&nbsp;ms** slot window.[^16] Like DMR CSBKs, standard P25 TSBK registration, affiliation, and channel-request messages carry a 24-bit subscriber unit ID rather than an ASCII call sign.

c. **NXDN Type-C and Type-D Trunking (NXDN TS&nbsp;1-A).** Inbound Common Access Channel ("CAC") frames last **80&nbsp;ms** (at 4800&nbsp;bps in 6.25&nbsp;kHz channels) or **40&nbsp;ms** (at 9600&nbsp;bps in 12.5&nbsp;kHz channels) and similarly transmit numeric unit/group identifiers and service requests without an embedded call-sign string.[^17]

d. **Passive Power-On, Roaming, Repeater Wake-Up, and Link-Establishment Signaling.** In a trunked or networked digital repeater system, a subscriber radio automatically transmits a brief registration or roaming-affiliation burst upon power-on, channel change, or site handoff—often without any subsequent PTT press or voice call. Likewise, conventional digital repeaters and HF ARQ/link-establishment systems exchange brief automated wake-up, polling, acknowledgment, or link-probe bursts prior to establishing a traffic session.

</div>

21\. Without a narrow exception in §&nbsp;97.119, an amateur operating unmodified surplus commercial DMR Tier&nbsp;III, P25, or NXDN equipment—hardware widely used by amateurs for emergency-communications interoperability and technical experimentation under §&nbsp;97.1(a)–(d)—technically violates §&nbsp;97.119(a) the moment the radio powers on and registers with an amateur trunked site, or requests a voice traffic channel before receiving a channel grant. Even on a subsequent voice call, the inbound control-channel burst occurs on the *control channel*, not the assigned *traffic channel*, so a literal reading of §&nbsp;97.119(a) ("must transmit its assigned call sign on its transmitting channel") could deem the control-channel request an "unidentified communication[] or signal[]."

22\. Rulemaking under 47&nbsp;C.F.R.&nbsp;§&nbsp;1.401 is required to create this control-burst exception because §&nbsp;97.119(a) explicitly exempts only "a space station or telecommand station," and §&nbsp;97.3(a)(45) restricts "telecommand station" to space-station control.[^4] Only an amendment to Part&nbsp;97 can add a narrow terrestrial digital-control analogue to §§&nbsp;97.119(a) and 97.215.

## VI. The Proposed Rule Preserves Self-Policing, Repeater Coordination, and Cooperative Spectrum Sharing

23\. The Commission properly requires any modification of §&nbsp;97.119 to protect amateur self-policing[^1] and third-party transparency,[^8] without decoupling traffic-channel identification from the transmitting station.[^7] Proposed §&nbsp;97.119(h) builds four interlocking safeguards directly into the rule text so that brief control bursts never become an anonymous or interfering channel:

<div class="sublist" markdown="1">

a. **Control-Only Scope and Protocol Necessity.** The exception applies only to brief automated control, registration, affiliation, polling, acknowledgment, or link-establishment bursts whose standardized protocol frames lack a call-sign field or precede traffic-channel establishment—such as 27.5&nbsp;ms DMR Tier&nbsp;III CSBKs, 32.92–45&nbsp;ms P25 ISPs, and 40–80&nbsp;ms NXDN CAC frames. Consistent with the Commission's existing telecommand provisions in §§&nbsp;97.119(a), 97.211, and 97.215—none of which impose an arbitrary millisecond ceiling—the rule relies on strict functional limits rather than an arbitrary duration cutoff, barring voice, chat, or bulk telemetry traffic.

b. **Open, Unencrypted Protocols (§&nbsp;97.113(a)(4)).** Every control burst must use an open, publicly documented, unencrypted protocol, ensuring third-party monitors and Commission staff can decode the Unit ID, opcode, and channel-request parameters directly over the air.

c. **Repeater Coordination and Listen-Before-Talk Discipline (§§&nbsp;97.101(b), (d), 97.205).** On amateur trunked and networked repeaters, inbound control bursts occur only on coordinated repeater input channels (§&nbsp;97.205(c)) in timed Slotted ALOHA/TDMA windows after locking onto the repeater's outbound control channel (`C_ALOHA` in DMR Tier&nbsp;III[^14] or OSP in P25[^16]), while the repeater continuously transmits its own §&nbsp;97.119(a) call sign on the outbound channel. On shared non-trunked channels, stations must employ Listen-Before-Talk ("LBT") or busy-channel sensing before transmitting a brief polling or link-probe burst, satisfying §&nbsp;97.101(b)'s duty to cooperate in selecting channels and §&nbsp;97.101(d)'s bar on willful interference.

d. **Unique Unit-ID Traceability, Controller Logging, and Full Traffic-Channel Identification.** Whenever a brief burst is directed to a repeater or trunked system, the burst must carry a unique numeric Unit ID or network address mapped to a licensed station, and the repeater or system controller must log active Unit-ID registrations and channel grants for a reasonable period (analogous to §&nbsp;97.309(b)(3)'s record-keeping mechanism)[^2] so any interference or anomalous registration can be traced immediately to the responsible licensee. Moreover, every subsequent voice, data, or message communication on a traffic channel or established link must transmit the station's complete over-the-air call sign under §&nbsp;97.119(a) and (b).

</div>

24\. Together, these requirements distinguish this proposal cleanly from *Dukish*, *Zook*, *Rolph*, and *UtahDRN*. Traffic-channel communications always carry the transmitting station's own call sign over the air; no encryption or off-air-only substitution is permitted on traffic channels; and brief control handshakes are functionally bounded, coordinated or LBT-gated, and fully traceable.

## VII. Proposed Rule Text

25\. Petitioner proposes that the Commission amend 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119(a) and (b)(3) and add §&nbsp;97.119(h) as follows (new text <u>underlined</u>; deleted text <del>struck through</del>; presented as illustrative proposed rule text for the Commission's consideration and refinement in a Notice of Proposed Rulemaking):

> **§&nbsp;97.119 Station identification.**
>
> (a) Each amateur station, except a space station<u>,</u> <del>or</del> telecommand station, <u>or a station transmitting a brief control, registration, affiliation, or link-establishment burst in accordance with paragraph&nbsp;(h) of this section,</u> must transmit its assigned call sign on its transmitting channel at the end of each communication, and at least every 10&nbsp;minutes during a communication, for the purpose of clearly making the source of the transmissions from the station known to those receiving the transmissions. No station may transmit unidentified communications or signals<u>, except as provided in paragraph&nbsp;(h) of this section</u>, or transmit as the station call sign, any call sign not authorized to the station.
>
> (b) * * *
>
> (3) By a RTTY <u>or data</u> emission using a specified digital code<u>, or by any digital phone or data emission using a publicly documented, unencrypted digital protocol whose technical characteristics permit third-party decoding,</u> when all or part of the communications are transmitted by a RTTY<u>,</u> <del>or</del> data<u>, or digital phone</u> emission<u>, provided that the station's complete assigned call sign (together with any indicator required by paragraphs&nbsp;(c) through (g) of this section) is transmitted at least once during each communication and at least every 10&nbsp;minutes during a communication</u>;
>
> \* \* \* \* \*
>
> <u>(h) *Brief control, registration, affiliation, and link-establishment bursts.* An amateur station may transmit a brief automated digital control burst without embedding its assigned call sign within that burst solely to convey system control, registration, affiliation, polling, acknowledgment, or link-establishment signaling where the standardized protocol frame lacks an alphanumeric call-sign field or precedes traffic-channel establishment, provided that:</u>
>
> <u>(1) The burst uses an open, publicly documented, unencrypted digital protocol in compliance with §&nbsp;97.113(a)(4) of this part;</u>
>
> <u>(2) The transmitting station cooperates in channel sharing and interference avoidance in accordance with §&nbsp;97.101(b) and (d) of this part by operating either on a coordinated repeater or trunked system channel under §&nbsp;97.205 of this part in timed response to outbound control signaling, or using listen-before-talk or busy-channel sensing prior to transmission;</u>
>
> <u>(3) Where the burst is transmitted to a repeater or trunked radio system, (i) the burst carries a unique numeric unit identifier or network address associated with the licensed station, (ii) the repeater or system controller maintains a log associating each active unit identifier with the corresponding station's call sign for a reasonable period to permit interference resolution, and (iii) the repeater or system transmits its own call sign on its outbound channel in accordance with paragraph&nbsp;(a) of this section; and</u>
>
> <u>(4) Every subsequent voice, data, or message communication on a traffic channel or established link identifies the transmitting station in full compliance with paragraphs&nbsp;(a) and (b) of this section.</u>

26\. Petitioner defers to the Commission on implementation details for refinement in a Notice of Proposed Rulemaking, including whether any maximum burst or transaction duration cap is needed beyond the functional limits above, whether a specific minimum controller log-retention interval (such as 30&nbsp;days, paralleling 47&nbsp;C.F.R.&nbsp;§&nbsp;97.309(b)(3)) should be specified, whether conforming cross-references in §&nbsp;97.309 should accompany the revision of §&nbsp;97.119(b)(3), and how best to coordinate any updates to §&nbsp;97.119(b) with related modernization proposals pending in WT&nbsp;Docket&nbsp;No.&nbsp;16-239, RM-11831, and GN&nbsp;Docket&nbsp;No.&nbsp;25-133.

## VIII. Conclusion

27\. For the foregoing reasons, Petitioner respectfully requests that the Commission institute a rulemaking proceeding pursuant to 47&nbsp;C.F.R.&nbsp;§&nbsp;1.401 to amend 47&nbsp;C.F.R.&nbsp;§&nbsp;97.119 as set forth above. Modernizing §&nbsp;97.119 in this manner will advance the Amateur Radio Service's public-interest purposes under 47&nbsp;C.F.R.&nbsp;§&nbsp;97.1(a)–(d), foster interoperability and technical experimentation, and eliminate regulatory ambiguity without compromising amateur self-policing or cooperative spectrum sharing.

<div class="signature" markdown="1">

Respectfully submitted,

<u>/s/ Reid Crowe</u>

Reid Crowe, N0RC<br>
6362 Payne St.<br>
Shawnee, KS 66226<br>
reid.crowe@gmail.com

*[Date to be added prior to filing]*

<div class="verification" markdown="1">

**VERIFICATION**

I declare under penalty of perjury that the foregoing is true and correct. Executed on *[date to be added prior to filing]*.

<u>/s/ Reid Crowe</u>

Reid Crowe

</div>

</div>

---

## Footnotes

[^1]: *Changes in Part&nbsp;97 With Regard to Amateur Radio Service Rules, 97.119(a) Station Identification; Proposed Changes in 47 CFR Part&nbsp;97 Section&nbsp;97.119; Amendment of Part&nbsp;97 of the Commission's Rules Governing the Amateur Radio Service to Provide for Recognition of Amateur Operators Who Have Served in the United States Military*, Order, DA&nbsp;07-3069, RM-11346, RM-11347, 22&nbsp;FCC&nbsp;Rcd&nbsp;12730, ¶¶&nbsp;4–5 (WTB&nbsp;MD released July&nbsp;9, 2007) (citing *Amendment of the Amateur Service Rules to Provide for Greater Use of Spread Spectrum Communication Technologies*, Report and Order, WT&nbsp;Docket&nbsp;No.&nbsp;97-12, 15&nbsp;FCC&nbsp;Rcd&nbsp;1481, 1488, ¶&nbsp;6 (1999), and *Waiver of Sections&nbsp;97.80(b) and 97.114(b)(4) of the Amateur Rules to Permit the Retransmission of Third-Party Traffic in Certain Situations*, Order, PR&nbsp;Docket&nbsp;No.&nbsp;85-105, 59&nbsp;Rad.&nbsp;Reg.&nbsp;(P&nbsp;&amp;&nbsp;F)&nbsp;1326, 1326, ¶&nbsp;2 (PRB&nbsp;1986)).


[^2]: 47&nbsp;C.F.R.&nbsp;§&nbsp;97.309(a)(1)–(4), (b).


[^3]: *Amendment of Part&nbsp;97 of the Commission's Amateur Radio Service Rules to Permit Greater Flexibility in Data Communications*, Report and Order and Further Notice of Proposed Rulemaking, FCC&nbsp;23-93, WT&nbsp;Docket&nbsp;No.&nbsp;16-239, ¶¶&nbsp;1–4, 8–10, 17–18 (adopted &amp; released Nov.&nbsp;13, 2023), https://www.fcc.gov/ecfs/search/search-filings/filing/1113186104448 (last visited Dec.&nbsp;11, 2026).


[^4]: 47&nbsp;C.F.R.&nbsp;§&nbsp;97.3(a)(45); *see also* 47&nbsp;C.F.R.&nbsp;§&nbsp;97.3(a)(44) (defining "telecommand").


[^5]: 47&nbsp;C.F.R.&nbsp;§&nbsp;97.3(c)(2), (c)(5), (c)(7).


[^6]: *Glen E. Zook*, Letter, DA&nbsp;09-2564, 24&nbsp;FCC&nbsp;Rcd&nbsp;14408 (WTB&nbsp;MD Dec.&nbsp;8, 2009); *Glen E. Zook*, Letter, DA&nbsp;10-879 (WTB&nbsp;MD dated May&nbsp;18, 2010); *Glen E. Zook*, Letter Order, DA&nbsp;12-795, 27&nbsp;FCC&nbsp;Rcd&nbsp;5317 (WTB&nbsp;MD May&nbsp;21, 2012).


[^7]: *Robert A. Dukish*, Letter Order, DA&nbsp;19-1054, RM-11826, at&nbsp;1–2 (WTB&nbsp;MD Oct.&nbsp;21, 2019), https://www.fcc.gov/ecfs/search/search-filings/filing/1021265366970 (last visited Dec.&nbsp;11, 2026).


[^8]: *Don Rolph*, Order, DA&nbsp;13-1918, RM-11699, ¶&nbsp;6 (WTB&nbsp;MD adopted Sept.&nbsp;17, 2013; released Sept.&nbsp;18, 2013), https://www.fcc.gov/ecfs/search/search-filings/filing/6017467776 (last visited Dec.&nbsp;11, 2026).


[^9]: Ron Kolarik, Petition for Rulemaking, RM-11831, ¶¶&nbsp;10–13 (filed Oct.&nbsp;9, 2018), https://www.fcc.gov/ecfs/search/search-filings/filing/100918881206 (last visited Dec.&nbsp;11, 2026).


[^10]: Chris Andrist, Scott Saunders, &amp; Utah Digital Repeater Network (UtahDRN), Amendment, INBOX-1.401 (filed July&nbsp;15, 2024), https://www.fcc.gov/ecfs/search/search-filings/filing/107153032718309 (last visited Dec.&nbsp;11, 2026).


[^11]: Comments of ARRL, the National Association for Amateur Radio, GN&nbsp;Docket&nbsp;No.&nbsp;25-133, at&nbsp;6–7 (dated Apr.&nbsp;11, 2025; filed Apr.&nbsp;15, 2025), https://www.fcc.gov/ecfs/search/search-filings/filing/10415128658385 (last visited Dec.&nbsp;11, 2026); *see also* ARRL Notice of Ex Parte Meeting, GN&nbsp;Docket&nbsp;No.&nbsp;25-133 &amp; WT&nbsp;Docket&nbsp;No.&nbsp;16-239, at&nbsp;1–2 (filed Dec.&nbsp;23, 2025), https://www.fcc.gov/ecfs/search/search-filings/filing/122320084082 (last visited Dec.&nbsp;11, 2026).


[^12]: Comments of Steven K. Stroh (N8GNJ), GN&nbsp;Docket&nbsp;No.&nbsp;25-133, at&nbsp;4 (filed Apr.&nbsp;14, 2025), https://www.fcc.gov/ecfs/search/search-filings/filing/10412237159703 (last visited Dec.&nbsp;11, 2026).


[^13]: ETSI TS&nbsp;102&nbsp;361-2 V2.5.1 (2023-05), *Digital Mobile Radio (DMR) Systems; Part&nbsp;2: DMR voice and generic services and facilities*, cls.&nbsp;5.4.3, 7.1.1.4–7.1.1.5, 7.2.18–7.2.19, https://www.etsi.org/deliver/etsi_ts/102300_102399/10236102/02.05.01_60/ts_10236102v020501p.pdf (last visited Dec.&nbsp;11, 2026); ETSI TS&nbsp;102&nbsp;361-1 V2.7.1 (2026-05), *Part&nbsp;1: DMR Air Interface (AI) protocol*, cls.&nbsp;4.2.1, 9.1.6, 9.1.8 &amp; tbls.&nbsp;9.7, 9.9, https://www.etsi.org/deliver/etsi_ts/102300_102399/10236101/02.07.01_60/ts_10236101v020701p.pdf (last visited Dec.&nbsp;11, 2026).


[^14]: ETSI TS&nbsp;102&nbsp;361-4 V1.12.1 (2023-07), *Digital Mobile Radio (DMR) Systems; Part&nbsp;4: DMR trunking protocol*, cls.&nbsp;5.4.2, 6.4.3–6.4.4 &amp; tbl.&nbsp;5.2, https://www.etsi.org/deliver/etsi_ts/102300_102399/10236104/01.12.01_60/ts_10236104v011201p.pdf (last visited Dec.&nbsp;11, 2026).


[^15]: TIA-102.AABF (P25 Link Control Word Formats and Messages); 47&nbsp;C.F.R.&nbsp;§&nbsp;97.113(a)(4); *see, e.g.*, Matt Cheramie, *Protocol Decoders, Part&nbsp;11: The Alias Hunt II — The Keystream, Dead Ends &amp; Ethics*, GopherTrunk (July&nbsp;30, 2026; updated Nov.&nbsp;2026) (documenting clean-room reverse-engineering of Motorola ASTRO&nbsp;25 `MFID 0x90` P25 Talker Alias byte-substitution cipher), https://gophertrunk.org/blog/deep-dives/protocol-decoders-11-alias-hunt-cryptanalysis/ (last visited Dec.&nbsp;11, 2026).


[^16]: TIA-102 Project&nbsp;25 Common Air Interface / Trunking Control Channel Inbound Signaling Packet (32.92&nbsp;ms data burst within a 37.5&nbsp;ms five-microslot or 45.0&nbsp;ms six-microslot Slotted ALOHA window).


[^17]: NXDN Common Air Interface TS&nbsp;1-A (defining Slow Associated Control Channel (SACCH) over-the-air aliasing and Common Access Channel (CAC) 80&nbsp;ms frames at 4800&nbsp;bps / 40&nbsp;ms frames at 9600&nbsp;bps).


[^18]: M17 Protocol Specification (48-bit base-40 encoded `SRC` call sign in Link Setup Frame protected by CRC-16 `0x5935`), https://m17foundation.org/ (last visited Dec.&nbsp;11, 2026); JARL D-STAR Digital Voice Specification (8-byte ASCII `MYCALL` header); Yaesu System Fusion C4FM Call Sign Data (`CSD`).


[^19]: FreeDV Digital Voice Specification (Codec&nbsp;2 speech with Varicode text and call-sign identification), https://freedv.org/ (last visited Dec.&nbsp;11, 2026).


[^20]: Steven Franke (K9AN), Bill Somerville (G4WJS), &amp; Joe Taylor (K1JT), *The FT4 and FT8 Communication Protocols*, QEX (2020), at&nbsp;1–4, https://wsjt.sourceforge.io/FT4_FT8_QEX.pdf (last visited Dec.&nbsp;11, 2026).
