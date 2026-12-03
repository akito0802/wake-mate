# Firebase設定
1. Firebase Consoleでプロジェクトを作成しWebアプリを登録。
2. firebase-config.js の null をWeb設定オブジェクトに置換。
3. AuthenticationでGoogleを有効化し、承認済みドメインに akito0802.github.io を追加。
4. GitHub PagesとFirebaseの別ドメイン間のリダイレクト認証はSafariのストレージ制限を受けるため、実機で検証し必要ならFirebase Hostingなど同一ドメイン構成に変更。
5. Firestoreは現段階で全拒否ルール。遠隔操作未実装。秘密鍵は登録しない。
