Most services delivered over the internet try to require some authentication: a human has to know Some Secret, which presumably is *easy for them to remember* and *difficult for others to guess*.  This is a tricky issue from the get-go, but let us ignore the pyschological problem; the *software* problem is that we want to arrange that: supposing perfect memory and inscrutability, *how* does one handle Authentication without letting the secret out?

## Public Key Encryption

So, some joker invented Public Key Encryption, whose idea is: build a pair (Pub,Priv) and a pair of general-purpose operations Enc(pub,msg) and Dec(priv,cyphr), hopefully such that Dec(Priv,Enc(Pub,msg)) = msg, but such that Pub says Very Little about Priv and, even knowing Pub, Enc(Pub,msg) says very little about either Pub or msg.

Even Better PKE happens when Enc and Dec are Inverse Bijections: because then the Private Individual can "decrypt" an already-plaintext message (which, hopefully still tells us Very Little about the Private Key) and Anyone Else can, "encrypt" the decrypted message to recover that plaintext, which serves as Authentication that the message indeed came from said Private Individual.

The Usual Way to Do This is to choose some Large Abelian Group such that Scaling Is Easy but Dividing Is Hard.  Or, more precisely, to Obscure some Abelian Group jiggered so that The Private Individual knows how to divide, but such that it is Hard to Guess if you don't know the Secret.  If you have a Group G and Happen to Know that (a b)== 1 modulo |G|, then you can publish (G,b) as your Public key and keep (a) private; then people can "encrypt" messages x ∈ G to you as (b x), and you can decrypt them as (a (b x) = x); or you can Authenticate Messages x from yourself as (a x) and they can Verify these messages by x = b (a x).  But, for this to work, it has to be difficult to guess (a) just from knowing b and G.

### RSA

RSA is the particular version of the above Encryption scheme in which G is [Z/(PQ)]* where P and Q are Large Prime Numbers, where b is probably some (2^x ± 1) (very little information!) and a is calculated by the euclidean algorithm showing b coprime to (P-1)(Q-1) --- which maybe necessitates a little hunting among nearby Ps and Qs to arrange that coprimality, but primes are rather thick...  What Actually gets Published as the "public key" then is the product PQ and the conventional x --- Now, there are some "messages" (Px) and (Qy) that are not properly in the *multiplicative-group*; however, the encryption/decryption scheme will still work for them: (ab)==1 modulo (Q-1) so (Px)^(ab)== Px mod Q and (Px)==0== (Px)^(ab) mod P ; so (Px)^(ab) == Px mod PQ.  (This argument actually works for any square-free modulus, but there are Good Reasons to prefer Semiprimes.)

#### Limits of RSA

Leaving aside the roughness of (P-1)/2 and (Q-1)/2, it should be possible to choose most of the bits of a semiprime (PQ) at random. There are, nonetheless, important limits on the strength of RSA: Primarily, it is obvious that the size of the smaller prime factor, say P, is the most obscurantism available; it has been since discovered that, since division runs reasonable-quickly (you can do fft convolution to help, too) knowing only the leading half of the bits of P, figuring out the rest, Just From Knowing P | PQ, is Relatively Easy.  Presumably, the remainders of dividing (PQ) by (P + e) tell us a surprising amount about -√P < e < √P?  So, the Entropy of a key with P ~ 2^(2^k) is actually at most 2^(k-1) bits.

It is also Very Desirable to seek P and Q such that (P-1)/2 and (Q-1)/2 are both [Rough](https://en.wikipedia.org/wiki/Rough_number), since hunting for small cycles in the multiplicative monoid Z/PQ is a good way to attack both the factors P and Q, or you might challenge the private-key-holder to prove who he is by precrypting a small-cycle generator of order k, which you can then translate into (a % k); or try forging private-key-authentications.

## Diffie-Helmann
###UNFINISHED

DH is an application of PKE, in which a message x is sent from (PQ) to (RS) by "authenticating" x as (x^a % PQ), breaking that into pieces that fit in RS in some standard way, and encrypting those pieces to RS.  Then the owner of RS can decrypt the pieces, assemble them, and use (PQ)'s public key to recover x, which he then can be sure was sent by (PQ).  This message x can then be used as a shared private key for symmetric encryption... 

