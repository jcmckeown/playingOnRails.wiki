Most services delivered over the internet try to require some authentication: a human has to know Some Secret, which presumably is *easy for them to remember* and *difficult for others to guess*.  This is a tricky issue from the get-go, but let us ignore the pyschological problem; the *software* problem is that we want to arrange that: supposing perfect memory and inscrutability, *how* does one handle Authentication without letting the secret out?

## Public Key Encryption

So, some joker invented Public Key Encryption, whose idea is: build a pair (Pub,Priv) and a pair of general-purpose operations Enc and Dec, with encodinng msg written Enc(msg,pub) and Dec(cyphr,priv), hopefully such that Dec(Priv,Enc(Pub,msg)) = msg, but such that Pub says Very Little about Priv and, even knowing Pub, Enc(Pub,msg) says very little about either Priv or msg.

Even Better PKE happens when Enc and Dec are Inverse Bijections: because then the Private Individual can "decrypt" an already-plaintext message (which, hopefully still tells us Very Little about the Private Key) and Anyone Else can, "encrypt" the decrypted message to recover that plaintext, which serves as Authentication that the message indeed came from said Private Individual.

The Usual Way to Do This is to choose some Large Abelian Group such that Scaling Is Easy but Dividing Is Hard.  Or, more precisely, to Obscure some Abelian Group jiggered so that The Private Individual knows how to divide, but such that it is Hard to Guess if you don't know the Secret.  If you have a Group G and Happen to Know that (a b)== 1 modulo |G|, then you can publish (G,b) as your Public key and keep (a) private; then people can "encrypt" messages x ∈ G to you as (b x), and you can decrypt them as (a (b x) = x); or you can Authenticate Messages x from yourself as (a x) and they can Verify these messages by x = b (a x).  But, for this to work, it has to be difficult to guess (a) just from knowing b and G.

### RSA

RSA is the particular version of the above Encryption scheme in which G is [Z/(PQ)]* where P and Q are Large Prime Numbers, where b is probably some (2^x ± 1) (very little information!) and a is calculated by the euclidean algorithm showing b coprime to (P-1)(Q-1) --- which maybe necessitates a little hunting among nearby Ps and Qs to arrange that coprimality, but primes are rather thick...  What Actually gets Published as the "public key" then is the product PQ and the conventional x --- Now, there are some "messages" (Px) and (Qy) that are not properly in the *multiplicative-group*; however, the encryption/decryption scheme will still work for them: (ab)==1 modulo (Q-1) so (Px)^(ab)== Px mod Q and (Px)==0== (Px)^(ab) mod P ; so (Px)^(ab) == Px mod PQ.  (This argument actually works for any square-free modulus, but there are Good Reasons to prefer Semiprimes.)

#### Limits of RSA

Leaving aside the roughness of (P-1)/2 and (Q-1)/2, it should be possible to choose most of the bits of a semiprime (PQ) at random. There are, nonetheless, important limits on the strength of RSA: Primarily, it is obvious that the size of the smaller prime factor, say P, is the most obscurantism available; it has been since discovered that, since division runs reasonable-quickly (you can do fft convolution to help, too) If one knows only the leading half of the bits of P, then figuring out the rest, Just From Knowing P | PQ, is Relatively Easy.  Presumably, the remainders of dividing (PQ) by (P + e) tell us a surprising amount about -√P < e < √P?  So, the Entropy of a key with P ~ 2^(2^k) is actually at most 2^(k-1) bits.

It is also Very Desirable to seek P and Q such that (P-1)/2 and (Q-1)/2 are both [Rough](https://en.wikipedia.org/wiki/Rough_number), since hunting for small cycles in the multiplicative monoid Z/PQ is a good way to attack both the factors P and Q, and to degrade the quality of authentication. E.g., you might challenge the private-key-holder to prove who he is by precrypting a small-cycle generator of order k, which you can then translate into (a % k); or try forging private-key-authentications.

## Diffie-Helmann
### UNFINISHED

DH is, roughly, an application of PKE, in which a message x is sent from one private individual to a second in the form 
> ` Enc(Dec(msg, priv1),pub2) `

so that the transmitted message Just Looks Like any PKEd message to the second individual, and the second individual can presumably Verify that the msg originates form the first.

Now, it may happen that Secondo *wants to talk privately* with Primo, but *maybe doesen't trust him*, (e.g., what if msg contains sneaky insinuations?).  So Instead of (e.g.) using msg directly as a shared secret between the two of them, Secondo replies with
> ` Enc(Dec(Dec(msg,priv1),priv2),pub1) `

and then both will know (and no-one else will)
> ` SharedSecret : Dec(Dec(msg,priv1),priv2)) `

and then it isn't even necessary that `msg` ever itself have been a secret!

## The Physical Security of PKE schemes

A friend of mine has quipped (and probably others have done similarly) that All Security begins in Physical Security.   There's no sense in worrying about how the linux kernel lets you boot into a superuser console if you aren't going to make it difficult to restart (or even Turn Off) a machine in the first place --- because a machine at restart is particularly ignorant and vulnerable anyway.

PKE schemes require SOMEONE to Hold On To a fairly large chunk of intrinsically-forgettable data.  It gets worse when one wants to use PKE-authentication for One Person on Several Devices, especially if he can't be physically handy to any two of them at the same time; and furthermore, you'd Probably Rather Not keep copies of your private key in Too Many Places --- especially if you can't assure the Physical Security of ALL those devices.

### the Protonic Idea

The team at Protonmail proposed and implemented the following idea:

 * Upon creating an account, the *browser* is asked to generate a Key Pair (pub,priv), and the *user* is asked to choose a Password pw. (which introduces the Usual Psychological Problems)
 * The browser sends the Public Key, and a *twist* TW(priv,pw) of the private key to the Server, which it retains associated with the user's identification in its database.  Neither the untwisted private key, nor the password itself, are recorded by protonmail.
 * Messages to the User are encrypted with pub.
 * Authentication then relies on the hopes that anyone claiming to be User will probably have to know the password in order to recover priv from its twisted form, and will probably have to be able to recover priv before they can decrypt messages.
 * the User CAN change his password, simply by telling the Server that he is doing so and specifying the New Twist TW(priv,pw').

... it is not clear what should be done if a user (or protonmail) ever suspects that his *keys* need to be expired/replaced.

Meanwhile, The User, in this set-up, has to trust those same assumptions, In Addition To: trusting that all the browsers he uses to check his protonmail
  * retain his private key for as long as it is needed
  * simultaneously protect his private key from other web-pages, other scripts running in the browser, other programs running On The Same Computer... 
  * AND Securely Forget the untwisted private key once he is done with it.
