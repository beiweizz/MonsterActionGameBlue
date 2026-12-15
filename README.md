# MONSTER ACTION BLUE ― 弓プレイヤー担当

> チーム制作の 3D モンスター討伐アクションゲームで、**弓タイプのプレイヤー**を担当しました。
> □ 長押しで弓を引き絞り、離すと矢を放つ「溜め撃ち」と、L1 集中モード中の「照準撃ち」を実装しています。

![ゲーム画面](docs/images/playground.png)



https://github.com/user-attachments/assets/2db0c018-1589-46fe-84c5-87a37a566629




| 項目 | 内容 |
|---|---|
| 制作期間 | 2026年10月〜11月（約 3 週間） |
| チーム人数 | 5 人（弓 / 魔法 / ボス / ショップ / 装備） |
| 担当 | 弓プレイヤー（攻撃アクション・矢・エフェクト） |
| 開発環境 | Unity 6（6000.3）/ C# / URP / Input System / TextMeshPro |
| チーム開発 | Git / GitHub（ブランチ運用・Pull Request でマージ） |
| プレイ動画 | 上部に掲載（MP4） |

---

## 担当した機能


### 全体フロー図
```mermaid
flowchart TD
    Start["□ ボタンを押す"] --> Load["弓を引く（Load）"]
    Load -->|"0.4秒経過"| Hold["構えて待機（Hold）"]

    Load -->|"回避（ローリング）"| Cancel["キャンセル"]
    Hold -->|"回避（ローリング）"| Cancel

    Load -->|"□ を離す"| JudgeTime{"引いた時間は1秒以上？"}
    Hold -->|"□ を離す"| JudgeTime

    JudgeTime -->|"1秒以上"| Charged["溜め矢を選択<br/>（高ダメージ・大サイズPrefab）"]
    JudgeTime -->|"1秒未満"| Normal["ふつうの矢を選択"]

    Charged --> Aim{"L1 集中モード中？"}
    Normal --> Aim

    Aim -->|"はい"| AimTarget["カメラ中央の照準方向へ<br/>（上下角度あり）"]
    Aim -->|"いいえ"| AimForward["キャラ正面へ水平"]

    AimTarget --> Spawn["矢を生成・発射<br/>（Rigidbody移動・Trigger判定）"]
    AimForward --> Spawn

    Spawn --> Hit{"何かに触れた？"}
    Hit -->|"いいえ"| Timeout{"一定時間経過？"}
    Timeout -->|"いいえ"| Hit
    Timeout -->|"はい"| Despawn["消滅"]

    Hit -->|"はい"| Ignore{"本人 または<br/>回避中（無敵）？"}
    Ignore -->|"はい"| Pass["すり抜けて飛行継続"]
    Pass --> Hit

    Ignore -->|"いいえ"| Damageable{"IDamageable あり？"}
    Damageable -->|"はい"| ApplyDmg["ApplyDamage でダメージ適用"]
    Damageable -->|"いいえ"| Obstacle["地形・障害物ヒット"]

    ApplyDmg --> Effect["ヒット位置にエフェクト生成"]
    Obstacle --> Effect
    Effect --> Despawn
```

### 機能まとめ表
| 項目 | 主な挙動・仕様 | ポイント・補足 |
| :--- | :--- | :--- |
| **1. 溜め撃ち** | □押下で `Load` → 0.4秒で `Hold`。<br>□を離したとき **1.0秒以上** で「溜め矢」、未満で「ふつうの矢」。 | 溜め矢は高ダメージ＆大サイズ別Prefab。<br>`Load` / `Hold` 中はローリングでキャンセル可能。 |
| **2. 照準撃ち** | L1集中モード中はカメラ中央の照準点へ発射。通常時はキャラ正面へ水平発射。 | 集中モード時は上下の角度も反映し、高い位置の標的も狙える。 |
| **3. 矢（BowArrow）** | `Rigidbody` で移動し、`Trigger` で判定。相手から `IDamageable` を取得し `ApplyDamage`。 | 撃った本人・無敵相手はすり抜け。<br>未ヒットのまま一定時間経過で消滅。 |
| **4. ヒットエフェクト** | 矢が当たった位置にエフェクトを生成。 | 着弾地点の視覚フィードバックを担当。 |



### 1. 溜め撃ち（□ 長押し → 離して発射）
- □ を押すと弓を引くモーション（Load）、0.4 秒たつと構えたまま待つモーション（Hold）に切り替わります。
- □ を離した時点で、引いていた時間が **1 秒以上なら「溜め矢」**、未満なら「ふつうの矢」を放ちます。
- 溜め矢はダメージが大きく、見た目も大きい別の Prefab を使っています。
- 引いている途中でも回避（ローリング）でキャンセルできます。


```mermaid
flowchart TD
    A["□ ボタンを押す"] --> B["弓を引くモーション（Load）"]
    B -->|"0.4秒経過"| C["構えたまま待機（Hold）"]
    B -->|"□ を離す"| D{"引いた時間は1秒以上？"}
    C -->|"□ を離す"| D
    D -->|"1秒以上"| E["溜め矢を発射<br/>（高ダメージ・大サイズPrefab）"]
    D -->|"1秒未満"| F["ふつうの矢を発射"]
    B -->|"回避（ローリング）"| G["キャンセル"]
    C -->|"回避（ローリング）"| G
```

### 2. 照準撃ち（L1 集中モード）
- 集中モード中は、カメラ中央の照準が指している点へ向かって矢を飛ばします。上下の角度も付くので、高い位置にあるボスの頭も狙えます。
- 通常時はキャラクターの正面へ水平に撃ちます。


```mermaid
flowchart TD
    A["矢を発射"] --> B{"L1 集中モード中？"}
    B -->|"はい"| C["カメラ中央の照準が指す点を取得"]
    C --> D["照準の点へ向けて発射<br/>（上下の角度も反映・ボスの頭なども狙える）"]
    B -->|"いいえ（通常時）"| E["キャラクターの正面へ水平に発射"]
```

### 3. 矢（BowArrow）
- Rigidbody で飛ばし、Trigger で当たりを判定しています。
- 当たった相手から `IDamageable` を探して、`ApplyDamage` でダメージを与えます。
- 撃った本人には当たらない、回避中（無敵）の相手はすり抜ける、何にも当たらなければ一定時間で消える、という処理を入れています。


```mermaid
flowchart TD
    A["矢を発射（Rigidbody移動・一定時間タイマー開始）"] --> B{"何かに触れた（Trigger）？"}
    B -->|"いいえ"| C{"一定時間が経過？"}
    C -->|"いいえ"| B
    C -->|"はい"| D["消滅"]
    B -->|"はい"| E{"撃った本人 または<br/>回避中（無敵）の相手？"}
    E -->|"はい"| F["すり抜け（無視して飛行継続）"]
    F --> B
    E -->|"いいえ"| G{"IDamageable を取得できる？"}
    G -->|"はい"| H["ApplyDamage でダメージ適用"]
    G -->|"いいえ"| I["地形・障害物などへのヒット処理"]
    H --> D
    I --> D
```

### 4. ヒットエフェクト
- 矢が当たった位置にエフェクトを出します。


```mermaid
flowchart TD
    A["矢がヒット（Trigger検知）"] --> B["ヒット位置（衝突座標）を取得"]
    B --> C["ヒットエフェクト（Particleなど）を生成"]
    C --> D["エフェクト再生"]
```
---
### 5. 独自プレイヤーモデル・リグの差し替え
- 独自に作成したヒューマノイドモデル（`olderBodyRig`）とテクスチャ（`olderbody_001`）を導入し、プレイヤーの表示モデルを差し替えました。
- 既存のアニメーション構造や武器・ソケットオブジェクトを接続し、弓の溜め撃ち・照準撃ちなどのアクションが独自モデル上でも動作するように組み込みました。
![独自プレイヤー画面](docs/images/older_body_rig.png) 

## 工夫したところ

### 時間の管理を「ステートの経過時間」に一本化した
共通の親クラスが持っている `StateTime`（攻撃を始めてからの秒数）だけで、引く・構える・放つ・戻るのタイミングを管理しました。<br>
`0.3f` 未満の短い入力（押してすぐ離す操作）や誤操作では発射せず、一定時間以上引いた場合のみ矢を放つようにしています。<br>
また、発射後、元の状態（待機など）へ戻るタイミングや、攻撃ステートを終了するタイミングも `StateTime` を基準に制御することで、溜め時間や遷移用のタイマー変数を別に持たずに済み、コードが短くなりました。

```csharp
if (!Input.AttackHeld)                      // □ を離した
{
    if (StateTime >= chargeTime)            // 1 秒以上引いていた
        Fire(chargedDamage, true, superArrowPrefab);
    else if (StateTime >= 0.3f)
        Fire(damage, false, arrowPrefab);
}
```

### 相手の種類を気にせずダメージを与えられるようにした
矢は「当たった相手がボスかカカシか」を知りません。共通インターフェース `IDamageable` を通してダメージを渡すだけです。
そのため、テスト用のカカシで確認した処理が、コードを変えずにそのままボスにも効きました。<br>
- 子オブジェクトのコライダーに当たっても `GetComponentInParent` で本体側の `IDamageable` を取得し、`IsAlive` で生存中の相手のみに適用しています。
- 相手ごとの個別処理に依存しないため、新しい敵が増えても矢側のコードを修正せずに済みます。
```csharp
IDamageable target = other.GetComponentInParent<IDamageable>();
if (target != null && target.IsAlive)
{
    var info = new DamageInfo(damage, hitPoint, transform.forward, owner, causesFlinch: flinch);
    if (target.ApplyDamage(info)) Destroy(gameObject);
}
```

### 「一度だけ実行する処理」をフラグで 1 回だけに制限した
構えのモーション（`Hold`）への切り替えは、毎フレーム呼ばれる処理の中で実行するとモーションが最初から再生し直されてガクガクになります。<br>
そこで`holdAnimStarted` フラグを使い、条件を満たした最初の1 回だけ切り替わるようにしました。<br>
攻撃を開始するタイミングで `holdAnimStarted` を `false` にリセットしているため、次の攻撃でも 0.4 秒経過したときに 1 回だけ `"BowHold"` に切り替わります。
```csharp
if (!holdAnimStarted && StateTime >= 0.4f) //0.4 秒たったら、1回だけ "BowHold" モーションに切り替え
{
    holdAnimStarted = true;
    CrossFade("BowHold");
}
```
### 既存リグ・アニメーション構造を活かしたモデル差し替え
一から別仕組みを作り直すのではなく、既存のプレイヤー階層やアニメーション・ソケット構造に合わせて独自モデル（`olderBodyRig`）とマテリアル／テクスチャ（`olderbody_001`）を接続しました。
- `Animator` と Avatar（`olderBodyRigAvatar`）の整合性を保ちながら差し替えることで、既存の操作・アクション基盤を活かしたまま見た目を刷新しました。
- 武器やソケットオブジェクトの接続位置を整理し、装備・発射時の破綻を防ぎました。

### 3Dアセット制作（スカルプト・リグ・テクスチャ）とUnity連携の一貫対応
モデリング／リギング（ZBrush / RizomUV / Blender）側の制作と Unity 側のインポート・コンポーネント接続を同一のワークフローで進めたため、モデル差し替え時に起きやすいスケール・軸・マテリアル反映のズレを現場で素早く切り分けて調整できました。
---

## 苦労したところと解決方法

| 問題 | 原因 | 解決 |
|---|---|---|
| ボス戦のシーンだと矢が出ない | 矢の Prefab を**シーン上のプレイヤーにだけ**設定していて、Prefab 本体が空のままだった | Prefab モードで設定し直した。シーンの上書きと Prefab の違いを理解できた |
| 矢がボスに当たっても HP が減らない | 矢が受け取ったダメージ量を保存しておらず、当たったときに消えるだけだった | ダメージ量と撃った人を変数に保存し、当たったときに `ApplyDamage` を呼ぶようにした |
| 撃った瞬間に矢が消える | 矢が自分の体の当たり判定に触れていた | 撃った本人とその子オブジェクトを当たり判定から除外した |
| 溜め矢とふつうの矢のダメージが逆 | `Fire()` に渡す引数を入れ違えていた | 動作確認用のカカシでダメージのログを見て気づき、修正した |
| 独自モデル差し替え時のアニメーション／ソケット接続 | モデル側（`olderBodyRig`）・Avatar・武器ソケットの接続対象や参照がズレると想定通りの挙動にならない | `Animator` の設定や `olderBodyRigAvatar`、マテリアル（`olderbody_001` 系）および武器・ソケットの接続先を順に確認して整理した |
---

## 担当したファイル

```
Assets/Game/Scripts/Battle/Player/Types/Bow/
  ├ PlayerTypeB_Bow.cs   … 弓プレイヤーの攻撃（PlayerBattleController を継承）
  └ BowArrow.cs          … 矢の移動と当たり判定
Assets/Game/Prefabs/Arrow.prefab, superArrow.prefab
Assets/Game/Animations/Player/PlayerB_Bow.controller（BowLoad / BowHold / BowRelease を追加）
```
Assets/Game/Prefabs/olderBodyRig.fbx, olderbody_001.jpg（独自プレイヤーモデル・テクスチャおよび関連プレハブ／ソケット設定）
---

## 学んだこと
- **継承**：移動・回避・被弾などの共通処理は親クラスに任せ、自分は攻撃部分だけを `override` して書く作り方を学びました。
- **インターフェース**：`IDamageable` のおかげで、ボス担当とお互いのコードを知らなくても連携できました。
- **チーム開発**：Prefab とシーンの設定の違い、`.meta` ファイルの意味、Pull Request でのマージの流れを、実際につまずきながら覚えました。

## 今後やりたいこと
- 溜めの段階を 3 段階にして、最大溜めで 3 本同時に撃つ
- 矢が刺さったまま残る演出
- 当たり判定を SphereCast に変えて、速い矢でもすり抜けないようにする
