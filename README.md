Last updated: 2026-12-05

# مكتبة pyjwkest للغة APL

مكتبة jwkest للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `jwkest`.

## التثبيت

```
عمار مكتبة تحميل pyjwkest
```

أو من داخل مشروعك:

```apl
استورد jwkest
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `jwkest`، فلازم تكون متسطبة:

```
pip install pyjwkest
```

## الكلمات اللي بتضيفها

**268 عنصراً عربياً** (الدوال: 262، الثوابت: 6).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جوكيست_أساس_64_إلى_لونج` | `jwkest.base64_to_long` | دالة |
| `جوكيست_أساس_64_ورل_إلى_لونج` | `jwkest.base64url_to_long` | دالة |
| `جوكيست_أضف_بادينج` | `jwkest.add_padding` | دالة |
| `جوكيست_اس_بايتات` | `jwkest.as_bytes` | دالة |
| `جوكيست_اس_ونيكود` | `jwkest.as_unicode` | دالة |
| `جوكيست_ايس_جكم_AES_GCM` | `jwkest.aes_gcm.AES_GCM` | دالة |
| `جوكيست_ايس_جكم_AES_GCM_تشانج_مفتاح` | `jwkest.aes_gcm.AES_GCM.change_key` | دالة |
| `جوكيست_ايس_جكم_AES_GCM_ديكريبت` | `jwkest.aes_gcm.AES_GCM.decrypt` | دالة |
| `جوكيست_ايس_جكم_AES_GCM_ينكريبت` | `jwkest.aes_gcm.AES_GCM.encrypt` | دالة |
| `جوكيست_ايس_جكم_جف_2_128_مول` | `jwkest.aes_gcm.gf_2_128_mul` | دالة |
| `جوكيست_ايس_جكم_ينفاليد_تاج_استثناء` | `jwkest.aes_gcm.InvalidTagException` | دالة |
| `جوكيست_ايس_جكم_ينفاليد_ينبوت_استثناء` | `jwkest.aes_gcm.InvalidInputException` | دالة |
| `جوكيست_ايس_مفتاح_وراب_ايس_وراب_مفتاح` | `jwkest.aes_key_wrap.aes_wrap_key` | دالة |
| `جوكيست_ايس_مفتاح_وراب_ايس_وراب_مفتاح_ويثباد` | `jwkest.aes_key_wrap.aes_wrap_key_withpad` | دالة |
| `جوكيست_ايس_مفتاح_وراب_ايس_ونوراب_مفتاح` | `jwkest.aes_key_wrap.aes_unwrap_key` | دالة |
| `جوكيست_ايس_مفتاح_وراب_ايس_ونوراب_مفتاح_اند_يف` | `jwkest.aes_key_wrap.aes_unwrap_key_and_iv` | دالة |
| `جوكيست_ايس_مفتاح_وراب_ايس_ونوراب_مفتاح_ويثباد` | `jwkest.aes_key_wrap.aes_unwrap_key_withpad` | دالة |
| `جوكيست_ايس_مفتاح_وراب_تيست` | `jwkest.aes_key_wrap.test` | دالة |
| `جوكيست_ب_64_د` | `jwkest.b64d` | دالة |
| `جوكيست_ب_64_د_ينك_ديك` | `jwkest.b64d_enc_dec` | دالة |
| `جوكيست_ب_64_ي` | `jwkest.b64e` | دالة |
| `جوكيست_ب_64_ي_ينك_ديك` | `jwkest.b64e_enc_dec` | دالة |
| `جوكيست_باد_سيجناتور` | `jwkest.BadSignature` | دالة |
| `جوكيست_باد_سينتاكس` | `jwkest.BadSyntax` | دالة |
| `جوكيست_باد_نوع` | `jwkest.BadType` | دالة |
| `جوكيست_بكدف2_ب_64_ينكود` | `jwkest.PBKDF2.b64encode` | دالة |
| `جوكيست_بكدف2_بكدف2` | `jwkest.PBKDF2.PBKDF2` | دالة |
| `جوكيست_بكدف2_بكدف2_أغلق` | `jwkest.PBKDF2.PBKDF2.close` | دالة |
| `جوكيست_بكدف2_بكدف2_اقرأ` | `jwkest.PBKDF2.PBKDF2.read` | دالة |
| `جوكيست_بكدف2_بكدف2_كريبت` | `jwkest.PBKDF2.PBKDF2.crypt` | دالة |
| `جوكيست_بكدف2_بكدف2_هيكسريد` | `jwkest.PBKDF2.PBKDF2.hexread` | دالة |
| `جوكيست_بكدف2_تيست_بكدف_2` | `jwkest.PBKDF2.test_pbkdf2` | دالة |
| `جوكيست_بكدف2_ستركسور` | `jwkest.PBKDF2.strxor` | دالة |
| `جوكيست_بكدف2_كريبت` | `jwkest.PBKDF2.crypt` | دالة |
| `جوكيست_جو_JWE` | `jwkest.jwe.JWE` | دالة |
| `جوكيست_جو_JWE_EC` | `jwkest.jwe.JWE_EC` | دالة |
| `جوكيست_جو_JWE_EC_ديك_سيتوب` | `jwkest.jwe.JWE_EC.dec_setup` | دالة |
| `جوكيست_جو_JWE_EC_ديكريبت` | `jwkest.jwe.JWE_EC.decrypt` | دالة |
| `جوكيست_جو_JWE_EC_ينك_سيتوب` | `jwkest.jwe.JWE_EC.enc_setup` | دالة |
| `جوكيست_جو_JWE_EC_ينكريبت` | `jwkest.jwe.JWE_EC.encrypt` | دالة |
| `جوكيست_جو_JWE_RSA` | `jwkest.jwe.JWE_RSA` | دالة |
| `جوكيست_جو_JWE_RSA_ديكريبت` | `jwkest.jwe.JWE_RSA.decrypt` | دالة |
| `جوكيست_جو_JWE_RSA_ينكريبت` | `jwkest.jwe.JWE_RSA.encrypt` | دالة |
| `جوكيست_جو_JWE_SYM` | `jwkest.jwe.JWE_SYM` | دالة |
| `جوكيست_جو_JWE_SYM_ديكريبت` | `jwkest.jwe.JWE_SYM.decrypt` | دالة |
| `جوكيست_جو_JWE_SYM_ينكريبت` | `jwkest.jwe.JWE_SYM.encrypt` | دالة |
| `جوكيست_جو_JWE_استثناء` | `jwkest.jwe.JWEException` | دالة |
| `جوكيست_جو_JWE_ديكريبت` | `jwkest.jwe.JWE.decrypt` | دالة |
| `جوكيست_جو_JWE_ينكريبت` | `jwkest.jwe.JWE.encrypt` | دالة |
| `جوكيست_جو_JW_ينك` | `jwkest.jwe.JWEnc` | دالة |
| `جوكيست_جو_JW_ينك_اوثينتيكاتيون_تاج` | `jwkest.jwe.JWEnc.authentication_tag` | دالة |
| `جوكيست_جو_JW_ينك_ب_64_اوثينتيكاتيون_تاج` | `jwkest.jwe.JWEnc.b64_authentication_tag` | دالة |
| `جوكيست_جو_JW_ينك_ب_64_بروتيكتيد_هيدير` | `jwkest.jwe.JWEnc.b64_protected_header` | دالة |
| `جوكيست_جو_JW_ينك_ب_64_سيفيرتيكست` | `jwkest.jwe.JWEnc.b64_ciphertext` | دالة |
| `جوكيست_جو_JW_ينك_ب_64_ينكريبتيد_مفتاح` | `jwkest.jwe.JWEnc.b64_encrypted_key` | دالة |
| `جوكيست_جو_JW_ينك_ب_64_ينكود_هيدير` | `jwkest.jwe.JWEnc.b64_encode_header` | دالة |
| `جوكيست_جو_JW_ينك_ب_64_ينيتياليزاتيون_فيكتور` | `jwkest.jwe.JWEnc.b64_initialization_vector` | دالة |
| `جوكيست_جو_JW_ينك_بروتيكتيد_هيدير` | `jwkest.jwe.JWEnc.protected_header` | دالة |
| `جوكيست_جو_JW_ينك_سيفيرتيكست` | `jwkest.jwe.JWEnc.ciphertext` | دالة |
| `جوكيست_جو_JW_ينك_هل_جو` | `jwkest.jwe.JWEnc.is_jwe` | دالة |
| `جوكيست_جو_JW_ينك_ينكريبتيد_مفتاح` | `jwkest.jwe.JWEnc.encrypted_key` | دالة |
| `جوكيست_جو_JW_ينك_ينيتياليزاتيون_فيكتور` | `jwkest.jwe.JWEnc.initialization_vector` | دالة |
| `جوكيست_جو_J_وي` | `jwkest.jwe.JWe` | دالة |
| `جوكيست_جو_J_وي_الج_2_كيتيب` | `jwkest.jwe.JWe.alg2keytype` | دالة |
| `جوكيست_جو_J_وي_ينك_سيتوب` | `jwkest.jwe.JWe.enc_setup` | دالة |
| `جوكيست_جو_RSA_ينكريبتير` | `jwkest.jwe.RSAEncrypter` | دالة |
| `جوكيست_جو_RSA_ينكريبتير_ديكريبت` | `jwkest.jwe.RSAEncrypter.decrypt` | دالة |
| `جوكيست_جو_RSA_ينكريبتير_ينكريبت` | `jwkest.jwe.RSAEncrypter.encrypt` | دالة |
| `جوكيست_جو_الج_2_كيتيب` | `jwkest.jwe.alg2keytype` | دالة |
| `جوكيست_جو_ايس_ديك` | `jwkest.jwe.aes_dec` | دالة |
| `جوكيست_جو_ايس_ينك` | `jwkest.jwe.aes_enc` | دالة |
| `جوكيست_جو_باراميتير_خطأ` | `jwkest.jwe.ParameterError` | دالة |
| `جوكيست_جو_بارتي_قيمة` | `jwkest.jwe.party_value` | دالة |
| `جوكيست_جو_ديكريبتيون_فيليد` | `jwkest.jwe.DecryptionFailed` | دالة |
| `جوكيست_جو_سيفير_صفّي` | `jwkest.jwe.cipher_filter` | دالة |
| `جوكيست_جو_صحيح_2_بيجينديان` | `jwkest.jwe.int2bigendian` | دالة |
| `جوكيست_جو_فاكتوري` | `jwkest.jwe.factory` | دالة |
| `جوكيست_جو_كانوت_ديكود` | `jwkest.jwe.CannotDecode` | دالة |
| `جوكيست_جو_كيسيز` | `jwkest.jwe.keysize` | دالة |
| `جوكيست_جو_ميثود_نوت_سوبورتيد` | `jwkest.jwe.MethodNotSupported` | دالة |
| `جوكيست_جو_نو_سويتابل_ECDH_مفتاح` | `jwkest.jwe.NoSuitableECDHKey` | دالة |
| `جوكيست_جو_نو_سويتابل_ديكريبتيون_مفتاح` | `jwkest.jwe.NoSuitableDecryptionKey` | دالة |
| `جوكيست_جو_نو_سويتابل_ينكريبتيون_مفتاح` | `jwkest.jwe.NoSuitableEncryptionKey` | دالة |
| `جوكيست_جو_نوت_سوبورتيد_الجوريثم` | `jwkest.jwe.NotSupportedAlgorithm` | دالة |
| `جوكيست_جو_ورونج_ينكريبتيون_الجوريثم` | `jwkest.jwe.WrongEncryptionAlgorithm` | دالة |
| `جوكيست_جو_ينكريبتير` | `jwkest.jwe.Encrypter` | دالة |
| `جوكيست_جو_ينكريبتير_ديكريبت` | `jwkest.jwe.Encrypter.decrypt` | دالة |
| `جوكيست_جو_ينكريبتير_ينكريبت` | `jwkest.jwe.Encrypter.encrypt` | دالة |
| `جوكيست_جوت_JWT` | `jwkest.jwt.JWT` | دالة |
| `جوكيست_جوت_JWT_باك` | `jwkest.jwt.JWT.pack` | دالة |
| `جوكيست_جوت_JWT_بيلود` | `jwkest.jwt.JWT.payload` | دالة |
| `جوكيست_جوت_JWT_ونباك` | `jwkest.jwt.JWT.unpack` | دالة |
| `جوكيست_جوت_ب_2_س_كونف` | `jwkest.jwt.b2s_conv` | دالة |
| `جوكيست_جوت_ب_64_ينكود_عنصر` | `jwkest.jwt.b64encode_item` | دالة |
| `جوكيست_جوت_قسّم_توكين` | `jwkest.jwt.split_token` | دالة |
| `جوكيست_جوس_DSA_سيجنير` | `jwkest.jws.DSASigner` | دالة |
| `جوكيست_جوس_DSA_سيجنير_سيجن` | `jwkest.jws.DSASigner.sign` | دالة |
| `جوكيست_جوس_DSA_سيجنير_فيريفي` | `jwkest.jws.DSASigner.verify` | دالة |
| `جوكيست_جوس_HMAC_سيجنير` | `jwkest.jws.HMACSigner` | دالة |
| `جوكيست_جوس_HMAC_سيجنير_سيجن` | `jwkest.jws.HMACSigner.sign` | دالة |
| `جوكيست_جوس_HMAC_سيجنير_فيريفي` | `jwkest.jws.HMACSigner.verify` | دالة |
| `جوكيست_جوس_JWS` | `jwkest.jws.JWS` | دالة |
| `جوكيست_جوس_JWS_استثناء` | `jwkest.jws.JWSException` | دالة |
| `جوكيست_جوس_JWS_الج_مفاتيح` | `jwkest.jws.JWS.alg_keys` | دالة |
| `جوكيست_جوس_JWS_سيجن_جسون` | `jwkest.jws.JWS.sign_json` | دالة |
| `جوكيست_جوس_JWS_سيجن_كومباكت` | `jwkest.jws.JWS.sign_compact` | دالة |
| `جوكيست_جوس_JWS_فيريفي_جسون` | `jwkest.jws.JWS.verify_json` | دالة |
| `جوكيست_جوس_JWS_فيريفي_كومباكت` | `jwkest.jws.JWS.verify_compact` | دالة |
| `جوكيست_جوس_JWS_فيريفي_كومباكت_فيربوس` | `jwkest.jws.JWS.verify_compact_verbose` | دالة |
| `جوكيست_جوس_JWS_هل_جوس` | `jwkest.jws.JWS.is_jws` | دالة |
| `جوكيست_جوس_JW_سيج` | `jwkest.jws.JWSig` | دالة |
| `جوكيست_جوس_JW_سيج_سيجن_ينبوت` | `jwkest.jws.JWSig.sign_input` | دالة |
| `جوكيست_جوس_JW_سيج_سيجناتور` | `jwkest.jws.JWSig.signature` | دالة |
| `جوكيست_جوس_JW_سيج_فاليد` | `jwkest.jws.JWSig.valid` | دالة |
| `جوكيست_جوس_J_وكس` | `jwkest.jws.JWx` | دالة |
| `جوكيست_جوس_J_وكس_الج_2_كيتيب` | `jwkest.jws.JWx.alg2keytype` | دالة |
| `جوكيست_جوس_J_وكس_بيك_مفاتيح` | `jwkest.jws.JWx.pick_keys` | دالة |
| `جوكيست_جوس_J_وكس_فرّغ_هيدير` | `jwkest.jws.JWx.dump_header` | دالة |
| `جوكيست_جوس_J_وكس_مفاتيح` | `jwkest.jws.JWx.keys` | دالة |
| `جوكيست_جوس_J_وكس_هيديرس` | `jwkest.jws.JWx.headers` | دالة |
| `جوكيست_جوس_PSS_سيجنير` | `jwkest.jws.PSSSigner` | دالة |
| `جوكيست_جوس_PSS_سيجنير_سيجن` | `jwkest.jws.PSSSigner.sign` | دالة |
| `جوكيست_جوس_PSS_سيجنير_فيريفي` | `jwkest.jws.PSSSigner.verify` | دالة |
| `جوكيست_جوس_RSA_سيجنير` | `jwkest.jws.RSASigner` | دالة |
| `جوكيست_جوس_RSA_سيجنير_سيجن` | `jwkest.jws.RSASigner.sign` | دالة |
| `جوكيست_جوس_RSA_سيجنير_فيريفي` | `jwkest.jws.RSASigner.verify` | دالة |
| `جوكيست_جوس_الج_2_كيتيب` | `jwkest.jws.alg2keytype` | دالة |
| `جوكيست_جوس_سيجنير` | `jwkest.jws.Signer` | دالة |
| `جوكيست_جوس_سيجنير_الج_خطأ` | `jwkest.jws.SignerAlgError` | دالة |
| `جوكيست_جوس_سيجنير_سيجن` | `jwkest.jws.Signer.sign` | دالة |
| `جوكيست_جوس_سيجنير_فيريفي` | `jwkest.jws.Signer.verify` | دالة |
| `جوكيست_جوس_فاكتوري` | `jwkest.jws.factory` | دالة |
| `جوكيست_جوس_فورمات_خطأ` | `jwkest.jws.FormatError` | دالة |
| `جوكيست_جوس_مب_2_بين` | `jwkest.jws.mp2bin` | دالة |
| `جوكيست_جوس_مبينت` | `jwkest.jws.mpint` | دالة |
| `جوكيست_جوس_نو_سويتابل_سيجنينج_مفاتيح` | `jwkest.jws.NoSuitableSigningKeys` | دالة |
| `جوكيست_جوس_ورونج_نوع_من_مفتاح` | `jwkest.jws.WrongTypeOfKey` | دالة |
| `جوكيست_جوس_ونكنون_سيجنير_الج` | `jwkest.jws.UnknownSignerAlg` | دالة |
| `جوكيست_جوس_يسار_هاش` | `jwkest.jws.left_hash` | دالة |
| `جوكيست_جوك_EC_مفتاح` | `jwkest.jwk.ECKey` | دالة |
| `جوكيست_جوك_EC_مفتاح_جلب_مفتاح` | `jwkest.jwk.ECKey.get_key` | دالة |
| `جوكيست_جوك_EC_مفتاح_حمّل_مفتاح` | `jwkest.jwk.ECKey.load_key` | دالة |
| `جوكيست_جوك_EC_مفتاح_ديسيرياليز` | `jwkest.jwk.ECKey.deserialize` | دالة |
| `جوكيست_جوك_EC_مفتاح_ديكريبتيون_مفتاح` | `jwkest.jwk.ECKey.decryption_key` | دالة |
| `جوكيست_جوك_EC_مفتاح_سيرياليز` | `jwkest.jwk.ECKey.serialize` | دالة |
| `جوكيست_جوك_EC_مفتاح_ينكريبتيون_مفتاح` | `jwkest.jwk.ECKey.encryption_key` | دالة |
| `جوكيست_جوك_JWK_استثناء` | `jwkest.jwk.JWKException` | دالة |
| `جوكيست_جوك_KEYS` | `jwkest.jwk.KEYS` | دالة |
| `جوكيست_جوك_KEYS_أضف` | `jwkest.jwk.KEYS.add` | دالة |
| `جوكيست_جوك_KEYS_ألحق` | `jwkest.jwk.KEYS.append` | دالة |
| `جوكيست_جوك_KEYS_اس_قاموس` | `jwkest.jwk.KEYS.as_dict` | دالة |
| `جوكيست_جوك_KEYS_حسب_كيد` | `jwkest.jwk.KEYS.by_kid` | دالة |
| `جوكيست_جوك_KEYS_حمّل_جوكس` | `jwkest.jwk.KEYS.load_jwks` | دالة |
| `جوكيست_جوك_KEYS_حمّل_فروم_ورل` | `jwkest.jwk.KEYS.load_from_url` | دالة |
| `جوكيست_جوك_KEYS_حمّل_قاموس` | `jwkest.jwk.KEYS.load_dict` | دالة |
| `جوكيست_جوك_KEYS_فرّغ_جوكس` | `jwkest.jwk.KEYS.dump_jwks` | دالة |
| `جوكيست_جوك_KEYS_كيدس` | `jwkest.jwk.KEYS.kids` | دالة |
| `جوكيست_جوك_KEYS_مفاتيح` | `jwkest.jwk.KEYS.keys` | دالة |
| `جوكيست_جوك_KEYS_مفتاح_أنواع` | `jwkest.jwk.KEYS.key_types` | دالة |
| `جوكيست_جوك_KEYS_وراب_أضف` | `jwkest.jwk.KEYS.wrap_add` | دالة |
| `جوكيست_جوك_RSA_مفتاح` | `jwkest.jwk.RSAKey` | دالة |
| `جوكيست_جوك_RSA_مفتاح_حمّل` | `jwkest.jwk.RSAKey.load` | دالة |
| `جوكيست_جوك_RSA_مفتاح_حمّل_مفتاح` | `jwkest.jwk.RSAKey.load_key` | دالة |
| `جوكيست_جوك_RSA_مفتاح_ديسيرياليز` | `jwkest.jwk.RSAKey.deserialize` | دالة |
| `جوكيست_جوك_RSA_مفتاح_سيرياليز` | `jwkest.jwk.RSAKey.serialize` | دالة |
| `جوكيست_جوك_RSA_مفتاح_ينكريبتيون_مفتاح` | `jwkest.jwk.RSAKey.encryption_key` | دالة |
| `جوكيست_جوك_SYM_مفتاح` | `jwkest.jwk.SYMKey` | دالة |
| `جوكيست_جوك_SYM_مفتاح_ديسيرياليز` | `jwkest.jwk.SYMKey.deserialize` | دالة |
| `جوكيست_جوك_SYM_مفتاح_سيرياليز` | `jwkest.jwk.SYMKey.serialize` | دالة |
| `جوكيست_جوك_SYM_مفتاح_ينكريبتيون_مفتاح` | `jwkest.jwk.SYMKey.encryption_key` | دالة |
| `جوكيست_جوك_بيم_سيرت_2_رسا` | `jwkest.jwk.pem_cert2rsa` | دالة |
| `جوكيست_جوك_جوك_وراب` | `jwkest.jwk.jwk_wrap` | دالة |
| `جوكيست_جوك_حمّل_جوكس` | `jwkest.jwk.load_jwks` | دالة |
| `جوكيست_جوك_حمّل_جوكس_فروم_ورل` | `jwkest.jwk.load_jwks_from_url` | دالة |
| `جوكيست_جوك_حمّل_كس_509_سيرت` | `jwkest.jwk.load_x509_cert` | دالة |
| `جوكيست_جوك_دي_سيرياليزاتيون_نوت_بوسيبل` | `jwkest.jwk.DeSerializationNotPossible` | دالة |
| `جوكيست_جوك_دير_2_رسا` | `jwkest.jwk.der2rsa` | دالة |
| `جوكيست_جوك_دير_سيرت_2_رسا` | `jwkest.jwk.der_cert2rsa` | دالة |
| `جوكيست_جوك_ديسير` | `jwkest.jwk.deser` | دالة |
| `جوكيست_جوك_ديكثاش` | `jwkest.jwk.dicthash` | دالة |
| `جوكيست_جوك_رسا_حمّل` | `jwkest.jwk.rsa_load` | دالة |
| `جوكيست_جوك_رسا_يق` | `jwkest.jwk.rsa_eq` | دالة |
| `جوكيست_جوك_سيرياليزاتيون_نوت_بوسيبل` | `jwkest.jwk.SerializationNotPossible` | دالة |
| `جوكيست_جوك_شا_256_ديجيست` | `jwkest.jwk.sha256_digest` | دالة |
| `جوكيست_جوك_شا_384_ديجيست` | `jwkest.jwk.sha384_digest` | دالة |
| `جوكيست_جوك_شا_512_ديجيست` | `jwkest.jwk.sha512_digest` | دالة |
| `جوكيست_جوك_فورمات_خطأ` | `jwkest.jwk.FormatError` | دالة |
| `جوكيست_جوك_كس_509_رسا_حمّل` | `jwkest.jwk.x509_rsa_load` | دالة |
| `جوكيست_جوك_كيتيمس_2_كيريبس` | `jwkest.jwk.keyitems2keyreps` | دالة |
| `جوكيست_جوك_كيريب` | `jwkest.jwk.keyrep` | دالة |
| `جوكيست_جوك_ماك_بوبليك_انسخ` | `jwkest.jwk.make_public_copy` | دالة |
| `جوكيست_جوك_مفتاح` | `jwkest.jwk.Key` | دالة |
| `جوكيست_جوك_مفتاح_أضف_كيد` | `jwkest.jwk.Key.add_kid` | دالة |
| `جوكيست_جوك_مفتاح_إلى_قاموس` | `jwkest.jwk.Key.to_dict` | دالة |
| `جوكيست_جوك_مفتاح_ثومبرينت` | `jwkest.jwk.Key.thumbprint` | دالة |
| `جوكيست_جوك_مفتاح_جلب_مفتاح` | `jwkest.jwk.Key.get_key` | دالة |
| `جوكيست_جوك_مفتاح_جلب_هاش` | `jwkest.jwk.Key.get_hash` | دالة |
| `جوكيست_جوك_مفتاح_ديسيرياليز` | `jwkest.jwk.Key.deserialize` | دالة |
| `جوكيست_جوك_مفتاح_سيرياليز` | `jwkest.jwk.Key.serialize` | دالة |
| `جوكيست_جوك_مفتاح_فروم_جوك_قاموس` | `jwkest.jwk.key_from_jwk_dict` | دالة |
| `جوكيست_جوك_مفتاح_فيريفي` | `jwkest.jwk.Key.verify` | دالة |
| `جوكيست_جوك_مفتاح_كومون` | `jwkest.jwk.Key.common` | دالة |
| `جوكيست_جوك_مفتاح_مفاتيح` | `jwkest.jwk.Key.keys` | دالة |
| `جوكيست_جوك_مفتاح_يق` | `jwkest.jwk.key_eq` | دالة |
| `جوكيست_جوك_هيدير_خطأ` | `jwkest.jwk.HeaderError` | دالة |
| `جوكيست_جوك_يمبورت_رسا_مفتاح` | `jwkest.jwk.import_rsa_key` | دالة |
| `جوكيست_جوك_يمبورت_رسا_مفتاح_فروم_ملف` | `jwkest.jwk.import_rsa_key_from_file` | دالة |
| `جوكيست_جوك_ينتار_2_نص` | `jwkest.jwk.intarr2str` | دالة |
| `جوكيست_جوكيست_استثناء` | `jwkest.JWKESTException` | دالة |
| `جوكيست_ساف_نص_كمب` | `jwkest.safe_str_cmp` | دالة |
| `جوكيست_كورفيس_جلب_كورف` | `jwkest.curves.get_curve` | دالة |
| `جوكيست_كورفيس_يمبليمينتيد_مفاتيح` | `jwkest.curves.implemented_keys` | دالة |
| `جوكيست_كونستانت_وقت_كومبار` | `jwkest.constant_time_compare` | دالة |
| `جوكيست_لونج_2_هيكسيق` | `jwkest.long2hexseq` | دالة |
| `جوكيست_لونج_2_ينتار` | `jwkest.long2intarr` | دالة |
| `جوكيست_لونج_إلى_أساس_64` | `jwkest.long_to_base64` | دالة |
| `جوكيست_منتهي` | `jwkest.Expired` | دالة |
| `جوكيست_ميسينج_مفتاح` | `jwkest.MissingKey` | دالة |
| `جوكيست_ورونج_رقم_من_أجزاء` | `jwkest.WrongNumberOfParts` | دالة |
| `جوكيست_ونكنون_الجوريثم` | `jwkest.UnknownAlgorithm` | دالة |
| `جوكيست_ونكنون_كيتيب` | `jwkest.UnknownKeytype` | دالة |
| `جوكيست_يك_ECC_استثناء` | `jwkest.ecc.ECCException` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف` | `jwkest.ecc.NISTEllipticCurve` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_اسم` | `jwkest.ecc.NISTEllipticCurve.name` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_بايتات_2_صحيح` | `jwkest.ecc.NISTEllipticCurve.bytes2int` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_بوبليك_مفتاح_فور` | `jwkest.ecc.NISTEllipticCurve.public_key_for` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_حسب_اسم` | `jwkest.ecc.NISTEllipticCurve.by_name` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_ده_ز` | `jwkest.ecc.NISTEllipticCurve.dh_z` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_سيجن` | `jwkest.ecc.NISTEllipticCurve.sign` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_صحيح_2_بايتات` | `jwkest.ecc.NISTEllipticCurve.int2bytes` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_فيريفي` | `jwkest.ecc.NISTEllipticCurve.verify` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_كومبريس` | `jwkest.ecc.NISTEllipticCurve.compress` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_مفتاح_زوج` | `jwkest.ecc.NISTEllipticCurve.key_pair` | دالة |
| `جوكيست_يك_NIST_يليبتيك_كورف_ونكومبريس` | `jwkest.ecc.NISTEllipticCurve.uncompress` | دالة |
| `جوكيست_يكسترا_ايس_كبك_هماك_ديكريبت` | `jwkest.extra.aes_cbc_hmac_decrypt` | دالة |
| `جوكيست_يكسترا_ايس_كبك_هماك_ينكريبت` | `jwkest.extra.aes_cbc_hmac_encrypt` | دالة |
| `جوكيست_يكسترا_بكس_5_تريم` | `jwkest.extra.pkcs5trim` | دالة |
| `جوكيست_يكسترا_بكس_5_حشو` | `jwkest.extra.pkcs5pad` | دالة |
| `جوكيست_يكسترا_جلب_مفاتيح_سيكلين_دجست` | `jwkest.extra.get_keys_seclen_dgst` | دالة |
| `جوكيست_يكسترا_فيريفيكاتيون_فيلور` | `jwkest.extra.VerificationFailure` | دالة |
| `جوكيست_يكسترا_كونكات_شا_256` | `jwkest.extra.concat_sha256` | دالة |
| `جوكيست_يكسترا_يكده_ديريف_مفتاح` | `jwkest.extra.ecdh_derive_key` | دالة |
| `جوكيست_يليبتيك_أضف` | `jwkest.elliptic.add` | دالة |
| `جوكيست_يليبتيك_إلى_بروجيكتيف` | `jwkest.elliptic.to_projective` | دالة |
| `جوكيست_يليبتيك_ادف` | `jwkest.elliptic.addf` | دالة |
| `جوكيست_يليبتيك_داوبليف` | `jwkest.elliptic.doublef` | دالة |
| `جوكيست_يليبتيك_سيجن_بيت` | `jwkest.elliptic.sign_bit` | دالة |
| `جوكيست_يليبتيك_فروم_بروجيكتيف` | `jwkest.elliptic.from_projective` | دالة |
| `جوكيست_يليبتيك_كورف_ق` | `jwkest.elliptic.curve_q` | دالة |
| `جوكيست_يليبتيك_مول` | `jwkest.elliptic.mul` | دالة |
| `جوكيست_يليبتيك_مولادب` | `jwkest.elliptic.muladdp` | دالة |
| `جوكيست_يليبتيك_مولادف` | `jwkest.elliptic.muladdf` | دالة |
| `جوكيست_يليبتيك_مولب` | `jwkest.elliptic.mulp` | دالة |
| `جوكيست_يليبتيك_مولف` | `jwkest.elliptic.mulf` | دالة |
| `جوكيست_يليبتيك_نيج` | `jwkest.elliptic.neg` | دالة |
| `جوكيست_يليبتيك_ي_فروم_كس` | `jwkest.elliptic.y_from_x` | دالة |
| `جوكيست_يليبتيك_يليمينت` | `jwkest.elliptic.element` | دالة |
| `جوكيست_يليبتيك_ينف` | `jwkest.elliptic.inv` | دالة |
| `جوكيست_يليبتيك_يوكليد` | `jwkest.elliptic.euclid` | دالة |
| `جوكيست_ينتار_2_بين` | `jwkest.intarr2bin` | دالة |
| `جوكيست_ينتار_2_لونج` | `jwkest.intarr2long` | دالة |
| `جوكيست_ينفاليد` | `jwkest.Invalid` | دالة |
| `جوكيست_ايس_مفتاح_وراب_MODE_ECB` | `jwkest.aes_key_wrap.MODE_ECB` | ثابت |
| `جوكيست_جو_DEC` | `jwkest.jwe.DEC` | ثابت |
| `جوكيست_جو_ENC` | `jwkest.jwe.ENC` | ثابت |
| `جوكيست_جوك_بريفيكس` | `jwkest.jwk.PREFIX` | ثابت |
| `جوكيست_جوك_بوستفيكس` | `jwkest.jwk.POSTFIX` | ثابت |
| `جوكيست_كورفيس_CURVE_P` | `jwkest.curves.CURVE_P` | ثابت |
