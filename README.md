# Hi there, I'm Kenji! 👋

> **Analysis → Creative Engineering → Visual Verification**

I am a **Unity Game Developer** who bridges the gap between abstract gameplay concepts and robust C# systems.
My philosophy is simple: **Great code should be invisible, but the fun should be tangible.**

[![Unity](https://img.shields.io/badge/Unity-6%2B-black?style=flat&logo=unity)](https://unity.com/)
[![Language](https://img.shields.io/badge/C%23-System%20Architecture-blue)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![Location](https://img.shields.io/badge/Location-UK%20%7C%20Japan-red)]()

---

### 🇯🇵 日本語のプロフィール (Click to Open)
<details>
<summary><strong>Unity ゲーム開発者 | ケンジ</strong></summary>

<br>

**「分析 → 創造的エンジニアリング → 視覚的検証」**

私は、抽象的なゲームプレイの概念と堅牢なC#システムとの橋渡しをするUnity開発者です。
私の哲学はシンプルです。**「コードは黒子であり、楽しさこそが主役であるべき」**。

仕様書通りに動くだけのエンジニアではなく、私は **テクニカルデザイン** を専門としています。標準的な実装よりも、ユーザー体験（UX）を最優先するための創造的な「解決策（Workarounds）」を見つけ出すことを得意としています。



**「制限の中でこそ、最大の創造」**


【課題解決のアプローチ例】


【Bot 対策】技術よりも「体験」を優先した話
既存のツールに頼らず、ゲームの体験や世界観を守る

運営中のゲームで不正アクセス対策が必要になった際、最初はGoogleの認証システム（reCAPTCHA等）の導入を検討しました。しかし、ゲームの起動直後に突然Webライクな認証画面が出るのは、プレイヤーの没入感を削ぐと感じました。

そこで、「認証もゲームにしてしまえばいい」と発想を転換しました。
ランダムな模様を順にタップさせるなど、ゲーム内のアセットを使った独自の認証ミニゲームを実装。これなら世界観を壊さず、Botも弾けます。

「技術的に一番正しい方法」ではなかったかもしれませんが、プレイヤー体験としては「一番心地よい方法」を選べたと自負しています。

- 不正対策でGoogle認証を入れる際、ゲームの没入感を損なわないよう、APIに頼らずゲーム内アセットで完結する「認証ミニゲーム」を考案・実装。



【Kinect】ハードの限界を「工夫」と「根性」で超えた話
センサーが認識しないなら、計算と運用でカバーし問題を解決する。

Kinectを使った魔法使いのゲーム開発にて。「杖を振って魔法陣を描く」仕様でしたが、Kinectは「手」は認識しても「細い杖」や「手首の角度」までは正確に取れませんでした。

そこで、ハイテクな画像認識に頼るのではなく、泥臭い調整で解決しました。
まず、大人と子供の立ち位置を床に指定して距離を固定。その上で、「人は杖をこう持つはずだ」という仮説のもと、手の位置座標に「杖の長さ分の補正値（オフセット）」を足して、杖の先端位置を仮想的に計算させました。

何百回も杖を振ってテストし、確率的に「ここにあるはずだ」という値を割り出す。
スマートな解決策ではありませんが、結果としてプレイヤーは違和感なく魔法陣を描けるようになりました。

* **Kinectが認識できない**「杖」の動きを表現するため、プレイヤーの立ち位置指定（運用）と、膨大なテストから導き出した「仮想オフセット値」（実装）を組み合わせ、直感的な操作感を実現。


**【現在のステータス】**
ロンドン（またはリモート）にて、インパクトのあるゲーム体験を共に作り上げる機会を探しています。

</details>

---

### 🧩 My Engineering Philosophy: "UX First"
Unlike typical engineers who stick strictly to specs, I specialize in **Technical Design**—finding creative engineering solutions to prioritize Player Immersion.

#### 【Signature Solves】

**🛡️ The "Diegetic" Bot Protection (UX First Security)**
* **Challenge:** Implementing standard ReCAPTCHA in a live game would break immersion with a jarring web popup.
* **Solution:** Designed an in-game verification mini-game where players tap randomized patterns using existing game assets.
* **Result:** Successfully blocked bots while keeping the player fully immersed. Not the "industry standard" way, but the **player-first** way.

**🪄 The Kinect Wand (Overcoming Hardware Limits)**
* **Challenge:** The Kinect sensor could track hands but couldn't detect the rotation of a thin wand.
* **Solution:** Implemented a predictive offset algorithm combinining fixed player positioning with a mathematical hypothesis of "human ergonomics."
* **Result:** Delivered a responsive wizarding experience that survived hundreds of hours of public use, proving that **math and ingenuity can outperform hardware specs.**

---

### 🚀 Featured Projects

| Project | Tech Stack | Description |
| :--- | :--- | :--- |
| **[Project Glass NPC Architecture](https://github.com/Kenji966/Project-Glass-NPC-Architecture)** | `FSM` `Delegate` `Unity 6` | A modular **Finite State Machine** for complex NPC lifecycles (Spawn → Order → React). Features O(1) state dispatching. |
| **[RPG Combat System](https://github.com/Kenji966/Rpg-Action-Character-Controller-Combat-System)** | `3C` `DOTween` `Cinemachine` | A full **3rd-person combat loop** with combo chaining, camera lock-on, and hit-stop feedback. |
| **[AR Educational Game](https://github.com/Kenji966/AR-Educational-Mini-Game)** | `AR Foundation` `Mobile` | An interactive learning game featuring **voice recognition**, localization, and dynamic UI. |

---

### 🛠 Tech Stack

**Core:**
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-100000?style=flat-square&logo=unity&logoColor=white)
![AR Foundation](https://img.shields.io/badge/AR_Foundation-000000?style=flat-square&logo=unity&logoColor=white)

**Architecture & Tools:**
`Finite State Machine (FSM)` `SOLID Principles` `Input System` `Cinemachine` `DOTween` `Git`

---

### 📫 Contact
* **Portfolio:** [Click Here](https://kenji-gamedev.vercel.app)
* **Email:** [Click Here](kin.ma9225@gmail.com)
