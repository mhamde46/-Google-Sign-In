
# -Google-Sign-In

try {
                          // 1️⃣ إعداد Google Sign-In
                          GoogleSignIn signIn = GoogleSignIn.instance;
                          await signIn.initialize(
                            serverClientId:
                                "360216550490-5d0j54abp0o9c2um85p1cg8ggq53429q.apps.googleusercontent.com",
                          );

                          // 2️⃣ تسجيل الدخول
                          GoogleSignInAccount? account =
                              await signIn.authenticate();
                          if (account == null)
                            return; // المستخدم ألغى تسجيل الدخول

                          print("account: $account");

                          // 3️⃣ الحصول على بيانات المصادقة لتسجيل الدخول في Firebase
                          final GoogleSignInAuthentication googleAuth =
                              await account.authentication;
                          final credential = GoogleAuthProvider.credential(
                            idToken: googleAuth.idToken,
                          );

                          // 4️⃣ تسجيل الدخول في Firebase
                          UserCredential userCredential = await FirebaseAuth
                              .instance
                              .signInWithCredential(credential);

                          final user = userCredential.user;

                          if (user != null) {
                            // 5️⃣ تخزين البيانات في Firestore
                            FirebaseFirestore.instance
                                .collection('users')
                                .doc(user.uid)
                                .set(
                                    {
                                  'displayName': account.displayName,
                                  'email': account.email,
                                  'photoUrl': account.photoUrl,
                                  'lastLogin': FieldValue.serverTimestamp(),
                                },
                                    SetOptions(
                                        merge:
                                            true)); // merge: true لتجنب الكتابة فوق البيانات القديمة

                            print("User info stored in Firestore!");

                            // 6️⃣ توجيه المستخدم للصفحة الرئيسية
                            Navigator.of(context).pushNamedAndRemoveUntil(
                                '/home', (route) => false);
                          }
                        } catch (e) {
                          print("Error signing in with Google: $e");
                          ScaffoldMessenger.of(context).showSnackBar(
                            SnackBar(content: Text("Login failed: $e")),
                          );
                        }
