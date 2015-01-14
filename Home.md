# protocol pitfalls

[RFC 5246: TLS 1.2][rfc5246]

-   [Alert attack][alert-attack]:
    alert records are not properly authenticated during handshake
-   Non-AEAD ciphers may not be safe:
    -   CBC permits [Lucky13 side-channel attack][lucky13]
        thus implementaion requires workarounds.
    -   [RC4 is biased][rc4-bias]
-   Non-DHE key exchange methods do not provide
    [forward secrecy][forward-secrecy].
-   Compression may leak sensitive data in certain places e.g. [CRIME]
-   Renegonation flaw

## Implementation pitfalls

-   [CCS injection][ccs-injection]: if CCS is carelessly accepted,
    it may cause bad results
    -   [agl's article][ccs-injection-agl]

# additional standards

-   [RFC 4492][rfc4492]: ECC
-   [RFC 5054][rfc5054]: Secure Remote Password for TLS
-   [RFC 5077][rfc5077]: Session resumption w/o server-side state
-   [RFC 5288][rfc5288]: GCM for TLS
-   [RFC 5289][rfc5289]: ECC for GCM/TLS
-   [RFC 5932][rfc5932]: Camellia
    -   patented :(
    -   http://crypto.stackexchange.com/questions/6530/why-is-camellia-suddenly-so-widely-used
-   [RFC 5746][rfc5746]: Renegotiation Indication Extension
-   [RFC 5764][rfc5764]: DTLS+SRTP
-   [RFC 5878][rfc5878]: Authorization Extensions
    -   experimental, does not seem useful
    -   "why?" http://ietf.10.n7.nabble.com/RFC-5878-why-td384749.html
-   [RFC 6066][rfc6066]: TLS Extension Definitions (including [sni])
-   [RFC 6091][rfc6091]: OpenPGP
-   [RFC 6176][rfc6176]: Prohibiting SSL 2.0
-   [RFC 6209][rfc6209]: ARIA
-   [RFC 6520][rfc6520]: Heartbeat extension
-   [RFC 7027][rfc7027]: Brainpool
    -    https://polarssl.org/kb/cryptography/elliptic-curve-performance-nist-vs-brainpool

## drafts

-   [TLS 1.3 draft][tls13]
    -   Removes non-DHE key exchange methods
    -   Removes non-AEAD ciphers
    -   Removes compression
-   [chacha20poly1305][chacha20poly1305-04]
    -   [Google uses it][google-chacha20poly1305]! (anyone else?)
    -   BoringSSL implements draft 04
    -   OpenSSL has `1.0.2-aead` branch which implements
        [draft 01][chacha20poly1305-01] (incompatible to draft 04)
-   [no-gmtunixtime]
    -   TLS 1.2 has `gmtunixtime` field but the value is not important
-   [TLS Curve25519 draft][tls-curve25519-05]
-   [false start][falsestart-00]: 1-RTT for full handshake
    -   [disabled][falsestart-agl] due to compatibility issues
-   [application layer protocol negotiation](http://tools.ietf.org/html/draft-ietf-tls-applayerprotoneg-05)
-   [channel id](http://tools.ietf.org/html/draft-balfanz-tls-channelid-01)
    -   implemented in boringssl
-   [fallback SCSV](http://tools.ietf.org/html/draft-bmoeller-tls-downgrade-scsv-01)
-   [padding](http://tools.ietf.org/html/draft-agl-tls-padding-03)
-   [EtM](http://tools.ietf.org/html/draft-ietf-tls-encrypt-then-mac-03)
-   [prohibiting rc4](http://tools.ietf.org/html/draft-ietf-tls-prohibiting-rc4-01)

# cryptographic algorithms

-   NIST ECC
    -   It's not easy to implement short Weierstrass curves in constant time:
        [safecurves]
    -   A lot of NIST curves contain obscure numbers: [BADA55]
-   AES/GCM: careless implementation may permit timing attack

# certifications

-   https://en.wikipedia.org/wiki/Extended_Validation_Certificate
-   http://www.certificate-transparency.org/
-   https://wiki.mozilla.org/CA:ImprovingRevocation

# resources

-   http://www.mitls.org/
    -   also contains TLS-related papers
-   https://istlsfastyet.com/
-   http://chimera.labs.oreilly.com/books/1230000000545?utm_source=istlsfastyet&utm_medium=referral&utm_campaign=tls
-   https://www.ssllabs.com/ssltest/
-   https://www.trustworthyinternet.org/ssl-pulse/
-   https://briansmith.org/browser-ciphersuites-01.html
-   https://www.feistyduck.com/library/openssl-cookbook/

[tls13]: http://tlswg.github.io/tls13-spec/
[CRIME]: http://en.wikipedia.org/wiki/CRIME_%28security_exploit%29
[forward-secrecy]: http://en.wikipedia.org/wiki/Forward_secrecy
[lucky13]: http://www.isg.rhul.ac.uk/tls/Lucky13.html
[ccs-injection]: http://ccsinjection.lepidum.co.jp/blog/2014-06-05/CCS-Injection-en/index.html
[ccs-injection-agl]: https://www.imperialviolet.org/2014/06/05/earlyccs.html
[alert-attack]: www.mitls.org/wsgi/alert-attack
[rfc4492]: http://tools.ietf.org/html/rfc4492
[rfc5054]: http://tools.ietf.org/html/rfc5054
[rfc5077]: http://tools.ietf.org/html/rfc5077
[rfc5246]: http://tools.ietf.org/html/rfc5246
[rfc5288]: http://tools.ietf.org/html/rfc5288
[rfc5289]: http://tools.ietf.org/html/rfc5289
[rfc5746]: http://tools.ietf.org/html/rfc5746
[rfc5764]: http://tools.ietf.org/html/rfc5764
[rfc5878]: http://tools.ietf.org/html/rfc5878
[rfc5932]: http://tools.ietf.org/html/rfc5932
[rfc6066]: http://tools.ietf.org/html/rfc6066
[rfc6091]: http://tools.ietf.org/html/rfc6091
[rfc6176]: http://tools.ietf.org/html/rfc6176
[rfc6209]: http://tools.ietf.org/html/rfc6209
[rfc6520]: http://tools.ietf.org/html/rfc6520
[rfc7027]: http://tools.ietf.org/html/rfc7027
[sni]: https://en.wikipedia.org/wiki/Server_Name_Indication
[safecurves]: http://safecurves.cr.yp.to/
[BADA55]: http://safecurves.cr.yp.to/bada55.html
[chacha20poly1305-01]: http://tools.ietf.org/html/draft-agl-tls-chacha20poly1305-01
[chacha20poly1305-04]: http://tools.ietf.org/html/draft-agl-tls-chacha20poly1305-04
[no-gmtunixtime]: http://tools.ietf.org/html/draft-mathewson-no-gmtunixtime-00
[secure-resumption]: https://secure-resumption.com/
[rc4-bias]: http://www.isg.rhul.ac.uk/tls/
[tls-curve25519-05]: http://tools.ietf.org/html/draft-josefsson-tls-curve25519-05
[falsestart-00]: http://tools.ietf.org/html/draft-bmoeller-tls-falsestart-00
[falsestart-agl]: https://www.imperialviolet.org/2012/04/11/falsestart.html
[google-chacha20poly1305]: http://googleonlinesecurity.blogspot.kr/2014/04/speeding-up-and-strengthening-https.html
