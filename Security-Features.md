## make_enc(alg,key=b"")

This Function Will Make You An instance Of Crypto Class That Contains A Chain Of Encryption Algorithm. In Fact You Are Free To Use Just One Or More.

Args/Kwargs :

    alg     ->    The Algorithm That Can Be Like Algorithms.XOR Or Like 
                    [Algorithms.XOR,Algorithms.Base64]
    
    key     ->    The Target Key That You Want To Use In Encryption Process.

Example :

    a = make_enc([Algorithms.XOR,Algorithms.Base64],10)
    a.enc("Hello")    # Encrypt "Hello" Equals "Qm9mZmU="
    a.dec("Qm9mZmU=") # Decrypt "Qm9mZmU" Equals "Hello"

