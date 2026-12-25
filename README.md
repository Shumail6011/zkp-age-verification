# Age Proof

**Prove you are over 21 without revealing your birthdate to the verifier.**

Age Proof is a **CSC-252 Information Security** course project (**Fall 2026**, Instructor: **Dr. Mudassar Raza**) at **Namal University**, demonstrating a zero-knowledge age gate with fictional records. It uses a Circom Groth16 proof in the browser and Netlify Functions for issuance, verification, and a protected response.

![Age Proof portal showing the issuer, browser, and verifier flow](docs/screenshots/portal.png)

[Technical report](docs/technical-report.pdf) · [Circuit documentation](circuits/README.md)

The screenshots illustrate the issuer, browser, and verifier flow: accepting an eligible custom birthday, denying the 21st-birthday case, and verifying protected access.

Eligibility begins at 00:00 UTC on the day after the 21st birthday. On the birthday itself, access is denied. Dates and the cutoff use UTC; leap-day handling follows the server's date policy and is covered by the tests.

## Tech Stack

* **Zero-Knowledge Circuits:** Circom, Groth16 (browser-side proving)
* **Cryptography:** Poseidon hash (commitment), Ed25519 (issuer signatures)
* **Frontend & API:** Vite, Netlify Functions, Netlify Blobs
* **Runtime:** Node.js 22+

## Run locally

Use Node.js 22 or later. From the project directory:

```sh
npm ci
npm run setup:local
npm test
npm run build
npm run dev:netlify
Open http://localhost:8888. The setup command creates a private .env file and refuses to overwrite an existing one. Netlify Dev runs the frontend and API functions together; running Vite alone does not provide the API. The server settings are AGE_ISSUER_PRIVATE_KEY, AGE_ISSUER_PUBLIC_KEY, and AGE_TOKEN_SECRET. Keep their values private and out of source control. Production needs its own independent values configured in Netlify.Try the demonstrationEach action zooms into the active parties. Hover over the arrow to inspect its values, choose Next to advance, and choose Proceed to return to the lab. The packet animation repeats every 2.8 seconds without a second request.Eligible adult21st birthdayA valid proof unlocks the protected response.The birthday itself is outside the policy.Select Eligible adult, or choose My own date and enter a demo birthday. Get a credential, create a proof, and verify it to request the protected response.Reset and try Underage. Proof creation cannot establish eligibility.Reset and try 21st birthday. It also cannot establish eligibility under the UTC policy.All records are fictional. The issuer supplies or validates the demo date and generates the salt, so it knows both. The verifier receives a signed commitment and proof rather than those private inputs. The browser, issuer, and verifier are delivered by the same application and deployment, so the deployment operator and delivered browser code are part of the trust boundary. This demo does not authenticate a real person's age or bind a record to an identity.ProtocolThe issuer generates a random salt, commits to the fictional birthdate with Poseidon, and signs the commitment, key ID and expiration with an Ed25519 key. The browser receives the date, salt, and credential.The verifier issues a fresh challenge and UTC cutoff. The browser proves knowledge of a birthdate and salt matching the commitment, with the date at or before the cutoff. The circuit also binds the salt to the challenge. Its public signals are the challenge binding, commitment, cutoff, and challenge, in that order.The verifier checks the issuer signature, credential and challenge expiration, public signals, and Groth16 proof. It atomically consumes the challenge before issuing a short-lived access cookie. The protected endpoint checks that cookie.Credentials expire after 15 minutes; challenges and access sessions expire after 5 minutes. A successful challenge can be consumed only once, with Netlify Blobs providing the conditional write. Rotating the issuer key pair immediately invalidates outstanding credentials. Rotating the token secret immediately invalidates outstanding challenges and access sessions. Deploy the proving key, wasm, and verification key as a matched set; changing the circuit or setup requires new matched artifacts and invalidates proofs from the old set.Key TakeawaysPrivacy by Design: Proving a claim (age > 21) without exposing raw personal data (birthdate).Replay Protection: Using one-time challenges and conditional writes to prevent proof reuse.End-to-End Trust Boundaries: Understanding the difference between issuer trust, verifier checks, and client-side proof generation.Validation and limitsnpm test exercises the UTC cutoff, proof verification, replay and access behavior, and underage rejection. npm run build builds the frontend. See circuits/README.md for circuit inputs, artifact verification, and setup provenance.The circuit compares bounded YYYYMMDD integers; it does not validate calendar dates or authenticate them. The issuer supplies the demo dates and is trusted to issue correct commitments. The Groth16 setup uses a verified public phase-one file and a fresh project contribution, but its phase two is a single-contributor educational setup rather than a production ceremony. This project is a teaching demonstration, not an identity or production age-verification service.Contributors & AcknowledgementsProject Team (Namal University): Shumaila Sarfraz & Maryam RashidCourse & Instructor: CSC-252 Information Security (Fall 2026) — Dr. Mudassar RazaOriginal Concept & Guidance: Special thanks to Abdul Moiz (abdul-m01z/zkp-age-verification) and his team (FAST-NUCES) for the initial architecture idea, guidance, and supervision throughout this project.