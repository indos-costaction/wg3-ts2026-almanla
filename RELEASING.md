# Releasing: Zenodo and the materials page

Publishing a release on GitHub does two things: Zenodo archives it and
assigns it a DOI, and the **Deploy site** workflow publishes that release to
<https://www.indos-costaction.eu/wg3-ts2026-almanla/>. Pushing to `main`
does neither. Running **Deploy site** by hand (Actions tab) redeploys the
latest release.

Zenodo takes the record's metadata from `.zenodo.json`, and the version from
the release tag. The materials page shows the same `.zenodo.json`. GitHub's
"Cite this repository" button reads `CITATION.cff`. Keep the two files in
agreement.

## 1. Before the first release

A Zenodo record is permanent, so:

- [ ] **Consent.** Both authors (Karel Mauricio López Vilaret and Moustafa
      Almanla) agree to publish the slides under CC BY 4.0, with a Zenodo DOI.
- [ ] **A clean PDF.** The current file is a WPS Presentation export with
      substituted fonts, overflowing text and blank screenshot areas
      (slides 33 to 35). Replace
      `slides/2026-09-30_BIDS-Manager_hands-on.pdf` with an export from the
      original application, with the fonts embedded. Keep the file name, or
      update `index.html` and `README.md`.
- [ ] **Metadata.** In both `CITATION.cff` and `.zenodo.json`, fill in
      Moustafa's affiliation (the `TODO`), and add both ORCIDs:
  - `CITATION.cff`: `orcid: "https://orcid.org/XXXX-XXXX-XXXX-XXXX"`;
  - `.zenodo.json`: `"orcid": "XXXX-XXXX-XXXX-XXXX"` (no URL).

The **Release metadata** check fails while any `TODO` is left or either file
is invalid, and **Deploy site** refuses to publish one.

## 2. Check that Zenodo is switched on

Zenodo only archives releases published while the switch is on.

1. Sign in to <https://zenodo.org/account/settings/github/> with the account
   that archives the other `indos-costaction/wg3-ts2026-*` repositories.
2. Click **Sync now** and turn on `indos-costaction/wg3-ts2026-almanla`.

A `zenodo.org` webhook then appears under **Settings > Webhooks**.

## 3. Publish the release

1. **Releases > Draft a new release**, new tag `1.0.0` on `main` (the other
   training school repositories use tags without a `v`), a line of notes,
   **Publish release**.
2. Check that the **Deploy site** run is green and the page shows the slides.

## 4. After the release

- Add the concept DOI badge to `README.md`, and the DOI to `CITATION.cff`
  (`doi:` and `identifiers:`), as in the other training school repositories.
- On the website (`_data/wg3_ts2026.yaml`): add a repository card with the
  DOI, and replace `pending: true` on the BIDS Manager session with a link to
  the slides.
