# ヘシアン被ダメ計算 (Heshan Damage Reduction Calculator)

[日本語](#japanese) | [English](#english) | [한국어](#korean)

---

<a id="japanese"></a>
## 日本語

「ヘシアン」の被ダメージ軽減率と最終的に受けるダメージを簡単に計算できるWebツールです。
各バフの被ダメ軽減効果を乗算で処理し、ゲーム内の実際のダメージ計算を正確にシミュレートできます。

### 特徴
* **リアルタイム計算:** バフのON/OFFを切り替えるだけで、最終ダメージと総合軽減率が即座に反映されます。
* **乗算による正確な計算:** 軽減バフが重なった際の乗算仕様に完全対応しています。
* **段階的なバフ設定:** 「個性」の星（★）の段階や、「装具」の種類（上着/メイル）をドロップダウンから選択可能です。
* **多言語対応:** 日本語、英語、韓国語の3言語をサポートしています。

### 使い方
1.  **ツールの起動:** 提供されたURL（GitHub Pagesなど）に、ChromeやSafariなどのWebブラウザでアクセスして使用します。
2.  **基礎ダメージの入力:** 画面右下の入力欄に、敵からの基礎ダメージを入力します。`+` `-` ボタンで100ずつ微調整も可能です。
    * **物理ダメージの場合:** 何もバフなどを入れず、そのままダメージを受けた数値が基礎ダメージとなります。
    * **魔法ダメージの場合:** EXスキルを装備中は、常時被ダメージ軽減が入っています。そのため、他のバフを付けずに受けたダメージから、EXスキルの軽減分を逆算する必要があります。例えば、EXスキルLv3（20%軽減）を装備している場合は、`実際に受けたダメージ ÷ 0.8` で割り戻した数値が正確な基礎ダメージとなります。
3.  **バフの切り替え:** リスト内の項目をクリックして、適用したい軽減バフをオン（緑色）にします。
4.  **オプションの選択:** 「個性」や「装具」など、段階があるものはドロップダウンから現在のステータスを選択してください。
5.  **結果の確認:** 画面上部に「最終受けるダメージ」と「総合軽減率」が表示されます。左側の表で計算の過程（各倍率）も確認できます。

---

<a id="english"></a>
## English

A simple web-based tool to calculate the final damage taken and total damage reduction rate for "Heshan".
This calculator processes multiple damage reduction buffs multiplicatively, allowing you to easily simulate real in-game damage values.

### Features
* **Real-time Calculation:** The final damage and total reduction rate update instantly as you toggle buffs.
* **Multiplicative Reduction:** Accurately calculates damage using multiplicative logic.
* **Adjustable Buffs:** Select specific reduction tiers for Traits (Star levels) and Equipment (Coat/Mail).
* **Multi-language Support:** Available in English, Japanese, and Korean.

### How to Use
1.  **Open the Tool:** Access the provided tool URL using any modern web browser.
2.  **Set Base Damage:** Enter the base incoming damage from the enemy in the bottom-right input field. You can use the `+` and `-` buttons to adjust by 100.
    * **For Physical Damage:** The raw damage value received without any active buffs is your base damage.
    * **For Magic Damage:** Damage reduction is constantly active while an EX skill is equipped. To find the base damage, you must reverse-calculate it from the damage received without other buffs. For example, if you have EX Skill Lv3 (20% reduction) equipped, divide the received damage by 0.8 (`Received Damage ÷ 0.8`) to get the correct base damage.
3.  **Toggle Buffs:** Click on the buff items in the list to activate or deactivate them.
4.  **Select Options:** For "Trait" and "Equipment", use the dropdown menus to select the appropriate level or type.
5.  **Check Results:** The calculated "Final Damage Taken" and "Total Reduction" rate will be displayed at the top, along with a detailed breakdown in the table.

---

<a id="korean"></a>
## 한국어

"헤시안"의 받는 피해 감소율과 최종적으로 받는 피해량을 쉽게 계산할 수 있는 웹 기반 도구입니다.
여러 피해 감소 버프를 곱연산으로 처리하여 실제 게임 내 피해량을 정확하게 시뮬레이션할 수 있습니다.

### 주요 기능
* **실시간 계산:** 버프를 켜고 끌 때마다 최종 피해량과 총 감소율이 즉시 업데이트됩니다.
* **정확한 곱연산 적용:** 게임 내 곱연산 방식을 정확하게 반영합니다.
* **세부 버프 설정:** "개성"의 성급(★) 단계나 "장신구"의 종류(겉옷/메일)를 드롭다운 메뉴에서 선택할 수 있습니다.
* **다국어 지원:** 한국어, 영어, 일본어를 지원합니다.

### 사용 방법
1.  **도구 실행:** 제공된 웹 페이지 URL에 브라우저(Chrome, Safari 등)로 접속하여 사용합니다.
2.  **기본 피해량 입력:** 화면 우측 하단의 입력창에 적의 기본 피해량을 입력합니다. `+` 및 `-` 버튼을 사용하여 100 단위로 조정할 수 있습니다.
    * **물리 피해의 경우:** 다른 버프가 없는 상태에서 그대로 받은 피해량이 기본 피해량이 됩니다.
    * **마법 피해의 경우:** EX 스킬을 장착 중일 때는 항상 피해 감소가 적용됩니다. 따라서 다른 버프를 적용하지 않은 상태에서 받은 피해량에 EX 스킬 감소분을 역산해야 합니다. 예를 들어, EX 스킬 Lv3(20% 감소)을 장착한 경우, `받은 피해량 ÷ 0.8`로 나누어 산출한 값이 정확한 기본 피해량입니다.
3.  **버프 전환:** 목록에서 적용할 버프 항목을 클릭하여 활성화(녹색) 또는 비활성화합니다.
4.  **옵션 선택:** "개성", "장신구" 항목은 드롭다운 메뉴를 사용하여 현재 상태에 맞는 옵션을 선택합니다.
5.  **결과 확인:** 화면 상단에 계산된 "최종 받는 피해"와 "총 피해 감소율"이 표시되며, 좌측 표에서 각 항목별 적용 배율을 확인할 수 있습니다.