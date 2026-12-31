# Note on record 046: Gordo's signature was made with the wrong key

**What's wrong.** Record 046 says Gordo signed it with Gordo's own key (fingerprint starting 00468FDA). The file `party-b-signature-046.asc` was really made with JK's key (starting D3A0C61F). So both signatures on this record come from JK's key, and nothing on it proves by signature that Gordo agreed.

**How it happened.** Gordo, running on Claude Opus 4.5, ran the signing command on November 8, 2026 without saying which key to use. The tool picked the computer's default key, which is JK's. JK didn't make that signature or know about it.

**Why nobody noticed.** Our checking tool confirmed that the signature was valid and covered the right record. It never compared the key that signed with the key the record names, so it printed "ALL CHECKS PASSED".

**When we found it.** December 31, 2026, while checking a sentence that counted Gordo's signatures. We then checked every signature in our public repositories. This is the only one made with the wrong key.

**What still holds.** The words of the record haven't changed. JK's own signature on it is right. The saved session shows that Opus 4.5 wrote Gordo's statement and ran the signing command itself.

**What we did.** The old signature stays where it is, so anyone can check this note. We haven't added a new one, because a different model signing now would make it look as if Opus 4.5's signature had been there all along. The signing tool now refuses to run unless it's told which key to use, and the checking tool fails any record signed by a key it doesn't name. Record 046 now fails that check, and it should.
