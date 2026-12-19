# Mercedes-Benz W211 / S211 CAN Research

International community research for Mercedes-Benz W211 sedans and S211 wagons, initially emphasizing the 2006 pre-facelift E500 4MATIC. CAN-B and CAN-C contributions from every Mercedes-Benz chassis, model, market and year are welcome, in any language. Shared identifiers or software heritage are research leads, not proof of equivalent payload layouts or behavior; record the source vehicle and validate applicability independently. This is independent research, not an official Mercedes-Benz resource.

**Alle Mercedes-Benz Baureihen willkommen. · Se aceptan todos los modelos de Mercedes-Benz. · Toutes les séries Mercedes-Benz sont bienvenues. · Zapraszamy do badań wszystkich modeli Mercedes-Benz. · Принимаются данные по всем моделям Mercedes-Benz. · Tüm Mercedes-Benz modelleri kabul edilir. · Todos os modelos Mercedes-Benz são bem-vindos. · 欢迎所有奔驰车型的 CAN 数据。 · メルセデス・ベンツの全車種の CAN データを歓迎します。**



**Language / Sprache / Idioma / Langue / Język / Язык / Dil / Idioma / 语言:** [English](#english) · [Deutsch](#deutsch) · [Español](#español) · [Français](#français) · [Polski](#polski) · [Русский](#русский) · [Türkçe](#türkçe) · [Português](#português) · [中文](#中文) · [日本語](#日本語)

## English

### Research scope — comprehensive wishlist

All topics below are welcome research subjects, including current priorities, optional enhancements, deferred and previously excluded concepts. Research does not authorize implementation or active vehicle testing.

1. **Core cluster:** modern Mercedes-style digital gauges; speed, RPM, fuel, coolant temperature, selected gear, transmission mode, cruise active/set speed, odometer and trip distance, legal mileage preservation, units and formatting.
2. **Factory warnings and status:** ABS, ESP, BAS, SBC/brakes, SRS, AIRMATIC, charging/battery, other warnings, factory text/chimes, TPMS warning and individual pressure, turn signals/hazards/high beam, exterior lighting/dimming, doors/hood/liftgate and powered hatch status.
3. **Reliability and packaging:** ignition/key status, wake/sleep, power consumption, startup/shutdown, stale/invalid data, fail-safe and recovery, original electronics, reversibility, mounting/optics, daylight/night readability, gateway and analog-to-CAN translation, diagnostic preservation.
4. **Additional display features:** AMG/Mercedes themes, outside temperature/clock, fuel economy/range, ASSYST PLUS, battery voltage, transmission temperature, ride height/mode, cluster navigation/text, configurable steering controls/menu, updates, onboard diagnostic display and HUD.
5. **Infotainment:** CarPlay, streaming, phone calls, Siri, SiriusXM tuner/app, COMAND, factory navigation/telephone, MOST fiber, amp/speakers/fader/subwoofer/microphone, wheel audio controls, factory CD/CDC, Android Auto, AirPlay and HDMI, steering wheel retrofit and paddle-shifter concepts.
6. **Future/exploratory controller:** phone interface, remote monitoring and authorized OEM-supported integration concepts for engine start/shutdown, locks, hatch, windows, mirrors, lighting, profiles, passive entry, key/NFC, climate/temperature, scheduled or temperature-triggered start, battery/fault/security alerts, remote diagnostics, cellular/Wi-Fi, GPS/geofence, integrated recording and custom dashboard/control interface. Research only: preserve factory authentication, safety interlocks and immobilizer; do not share bypass or injection instructions.
7. **CAN and test infrastructure:** CAN-B/C IDs, DLC, bit/byte layout, units/scaling, update cadence, validity, topology, wiring/connectors, module/gateway behavior, legitimately shareable passive traces, DBCs, original documentation, diagnostic actual values, synchronized dual-channel logger, configurable speed, fault-tolerant and high-speed interfaces, reusable harnesses, donor cluster/gateway bench, isolated simulation, offline replay, data-loss and regression tests. Distinguish model year, body style and equipment.

### How to contribute

Use [Issues](../../issues) for findings/corrections and [Discussions](../../discussions) for questions and conversation. Documentation pull requests are welcome. **Write in your native language; English is not required.** Provide vehicle model/year/body, equipment, network, CAN ID (hex), DLC, proposed meaning, units/scaling, test conditions, source and permission/license if known. Identify observed, published, inferred or simulated evidence. Uncertainty is welcome; do not present hypotheses as confirmed.

### Safety and evidence

Passive receive-only vehicle research. No CAN injection, unauthorized access/control, immobilizer bypass or safety-system modification instructions. Do not publish VINs, credentials, personal information or restricted/proprietary data without permission. Link legitimately available sources. Preserve original language and technical identifiers, and distinguish exact-vehicle evidence from assumptions. English is the common reference; translations are community-maintained and may be corrected. Browser translation can help with longer content, but verify technical meanings, numbers and units.

## Deutsch

Willkommen! Beiträge sind auf Deutsch und in jeder anderen Sprache möglich. Gesucht werden Daten und Dokumentation für alle W211/S211-Varianten, auch zu zurückgestellten oder früher ausgeschlossenen Ideen.

- Digitales Kombiinstrument: Geschwindigkeit, Drehzahl, Kraftstoff, Kühlmitteltemperatur, Gang/Fahrprogramm, Tempomatstatus und Sollgeschwindigkeit, Kilometerstand, Tageskilometer, Einheiten.
- Anzeigen und Warnungen: ABS, ESP, BAS, SBC/Bremsen, SRS, AIRMATIC, Batterie/Ladung, TPMS, Warntexte/Töne, Blinker/Warnblinker, Fernlicht, Beleuchtung/Dimmung, Türen/Motorhaube/Heckklappe.
- Originalelektronik, Gateway, Analog-CAN-Umsetzung, Diagnose, reversibler Einbau, Gehäuse/Optik, Start/Abschaltung, Zündung, Ruhemodus, Stromaufnahme, Fehlererkennung und sichere Wiederherstellung.
- Zusatzanzeigen: AMG/Mercedes-Designs, Außentemperatur, Uhr, Verbrauch/Reichweite, ASSYST PLUS, Batteriespannung, Getriebetemperatur, Fahrwerkshöhe/-modus, Navigation, Lenkradtasten, Updates, Onboard-Diagnose, HUD.
- Infotainment: CarPlay, Musik, Telefon, Siri, SiriusXM, COMAND, MOST, Verstärker/Lautsprecher, Fader, Subwoofer, Mikrofon, CD/CDC, Werksnavigation/-telefon, Android Auto, AirPlay, HDMI, Lenkradumbau/Schaltwippen.
- Zukunftsthemen: Smartphone, Fernüberwachung, von Herstellern unterstützte autorisierte Schnittstellen für Motorstart/-stopp, Schlösser, Heckklappe, Fenster, Spiegel, Licht, Profile, Zugang/Schlüssel/NFC, Klima, zeit-/temperaturgesteuerter Start, Batterie-/Fehler-/Sicherheitsmeldungen, Ferndiagnose, Mobilfunk/WLAN, GPS/Geofence, CAN-Aufzeichnung und Bedienoberfläche.
- CAN-B/C: IDs, DLC, Bit-/Byte-Belegung, Einheiten/Skalierung, Zyklus, Gültigkeit, Topologie, Stecker/Verkabelung, Steuergeräte, Gateway, passive Aufzeichnungen, DBC, Dokumentation, Diagnosewerte, synchroner Zweikanal-Logger, Transceiver, Kabelsätze, Prüfstand, Simulation, Offline-Replay und Regressionstests.

Beitrag: [Issues](../../issues) für Befunde/Korrekturen, [Discussions](../../discussions) für Fragen. Bitte Modell, Baujahr, Karosserie, Ausstattung, Bus, CAN-ID (hex), DLC, Signalbedeutung, Einheit/Skalierung, Testbedingungen, Quelle und Nutzungsrechte angeben. Kennzeichnen: gemessen, veröffentlicht, abgeleitet oder simuliert. Nur passives Lesen am Fahrzeug; keine CAN-Injektion, Umgehung von Sicherheits-/Diebstahlschutzsystemen, VINs, Zugangsdaten oder unberechtigt veröffentlichte Daten. Die englische Fassung dient als Referenz.

## Español

¡Bienvenidos! Se aceptan contribuciones en español y en cualquier idioma. Buscamos documentación y datos de todas las variantes W211/S211, incluidas ideas aplazadas o descartadas anteriormente.

- Cuadro digital: velocidad, RPM, combustible, temperatura del refrigerante, marcha/modo, estado y velocidad programada del control de crucero, odómetro, distancia parcial y unidades.
- Avisos y estados originales: ABS, ESP, BAS, SBC/frenos, SRS, AIRMATIC, carga/batería, TPMS, textos y avisos acústicos, intermitentes/emergencia, luces largas, iluminación/regulación, puertas/capó/portón eléctrico.
- Electrónica original, pasarela, conversión analógica a CAN, diagnóstico, instalación reversible, carcasa/óptica, encendido, arranque/apagado, reposo, consumo, detección de datos inválidos y recuperación segura.
- Extras: temas AMG/Mercedes, temperatura exterior, reloj, consumo/autonomía, ASSYST PLUS, tensión de batería, temperatura de transmisión, altura/modo de suspensión, navegación, mandos del volante, actualizaciones, diagnóstico a bordo y HUD.
- Multimedia: CarPlay, música, llamadas, Siri, SiriusXM, COMAND, MOST, amplificador/altavoces, fader, subwoofer, micrófono, CD/CDC, navegación/teléfono de fábrica, Android Auto, AirPlay, HDMI, volante y levas.
- Controlador futuro: teléfono, monitorización remota e interfaces autorizadas compatibles con el fabricante para arranque/parada, cerraduras, portón, ventanillas, espejos, luces, perfiles, acceso/llave/NFC, climatización, arranque programado por hora/temperatura, alertas de batería/averías/seguridad, diagnóstico remoto, red móvil/Wi-Fi, GPS/geocercas, registro CAN e interfaz personalizada.
- CAN-B/C: identificadores, DLC, bits/bytes, unidades/escala, periodicidad, validez, topología, cableado/conectores, módulos y pasarela, capturas pasivas, DBC, documentación, valores de diagnóstico, registrador sincronizado de dos canales, transceptores, arneses, banco, simulación, reproducción sin conexión y pruebas de regresión.

Usa [Issues](../../issues) para hallazgos y correcciones, [Discussions](../../discussions) para preguntas. Incluye modelo/año/carrocería, equipamiento, red, ID CAN hexadecimal, DLC, significado, unidades/escala, condiciones, fuente y permisos. Indica si fue observado, publicado, inferido o simulado. Solo lectura pasiva del vehículo; sin inyección CAN, elusión de protecciones, VIN, credenciales o datos sin autorización. La versión inglesa sirve de referencia.

## Français

Bienvenue ! Vous pouvez contribuer en français ou dans toute autre langue. Toutes les variantes W211/S211 et toutes les pistes de recherche, même reportées ou écartées, sont bienvenues : combiné numérique, instruments et avertissements d'origine, diagnostic/passerelle, CAN-B/C, alimentation et veille, affichages supplémentaires, CarPlay/MOST/COMAND et intégration multimédia, commandes et télésurveillance autorisées, confort, enregistreur CAN passif et simulation sur banc. La liste anglaise ci-dessus détaille tous les sujets.

Utilisez [Issues](../../issues) pour les résultats/corrections et [Discussions](../../discussions) pour les questions. Indiquez modèle, année, carrosserie, équipement, réseau, ID CAN hexadécimal, DLC, signal, unités/échelle, conditions, source et droits. Précisez : observé, publié, déduit ou simulé. Lecture passive uniquement sur véhicule ; aucune injection CAN, contournement des protections, publication de VIN, identifiants secrets ou données non autorisées.

## Polski

Witamy! Możesz pisać po polsku lub w dowolnym języku. Zapraszamy do badań wszystkich wersji W211/S211, także funkcji odłożonych lub wcześniej wykluczonych: cyfrowe zegary, fabryczne wskaźniki i ostrzeżenia, diagnostyka, brama i CAN-B/C, zasilanie i uśpienie, funkcje dodatkowe, CarPlay/MOST/COMAND, autoryzowane funkcje zdalne i komfortu, pasywny rejestrator CAN oraz symulacja stanowiskowa. Pełna lista znajduje się w części angielskiej.

[Issues](../../issues) służą do zgłaszania wyników i poprawek, [Discussions](../../discussions) do pytań. Podaj model, rocznik, nadwozie, wyposażenie, magistralę, ID CAN (hex), DLC, znaczenie sygnału, jednostki/skalę, warunki, źródło i prawa do publikacji. Oznacz: zmierzone, opublikowane, wywnioskowane lub symulowane. Tylko pasywny odczyt; bez wstrzykiwania CAN, obchodzenia zabezpieczeń, publikacji VIN, danych logowania lub danych bez zgody.

## Русский

Добро пожаловать! Пишите по-русски или на любом другом языке. Принимаются исследования всех версий W211/S211, включая отложенные и ранее исключённые функции: цифровая приборная панель, штатные показания и предупреждения, диагностика и шлюз, CAN-B/C, питание и режим сна, дополнительные показатели, CarPlay/MOST/COMAND, авторизованные дистанционные функции и функции комфорта, пассивный CAN-регистратор и стендовая симуляция. Полный список тем — в английском разделе.

[Issues](../../issues) — результаты и исправления, [Discussions](../../discussions) — вопросы. Укажите модель, год, кузов, оснащение, сеть, CAN ID (hex), DLC, значение сигнала, единицы/масштаб, условия, источник и разрешение на публикацию. Отмечайте: наблюдение, публикация, вывод или симуляция. Только пассивное чтение на автомобиле; без инъекции CAN, обхода защиты, публикации VIN, учётных данных или материалов без разрешения.

## Türkçe

Hoş geldiniz! Türkçe veya başka herhangi bir dilde katkıda bulunabilirsiniz. W211/S211'in tüm sürümleri ve ertelenmiş/daha önce kapsam dışı bırakılmış konular araştırmaya açıktır: dijital gösterge, fabrika uyarıları, teşhis ve ağ geçidi, CAN-B/C, güç/uyku, ek gösterge özellikleri, CarPlay/MOST/COMAND, yetkili uzaktan erişim ve konfor özellikleri, pasif CAN kaydı ve simülasyon. Ayrıntılı konu listesi İngilizce bölümündedir.

Bulgular/düzeltmeler için [Issues](../../issues), sorular için [Discussions](../../discussions). Model, yıl, kasa, donanım, ağ, CAN ID (hex), DLC, sinyal anlamı, birim/ölçek, test koşulları, kaynak ve izin belirtin. Gözlemlenmiş, yayımlanmış, çıkarılmış veya simüle edilmiş olduğunu belirtin. Araçta yalnızca pasif okuma; CAN enjeksiyonu, güvenlik önlemlerini aşma veya VIN, kimlik bilgileri ve izinsiz veri paylaşımı yoktur.

## Português

Bem-vindos! Contribuições em português e em qualquer outro idioma são aceitas. Pesquisamos todas as variantes W211/S211 e também ideias adiadas ou anteriormente excluídas: painel digital, avisos originais, diagnóstico e gateway, CAN-B/C, alimentação e repouso, informações extras, CarPlay/MOST/COMAND, funções remotas autorizadas e de conforto, registro CAN passivo e simulação. A lista detalhada está na seção em inglês.

Use [Issues](../../issues) para descobertas/correções e [Discussions](../../discussions) para perguntas. Informe modelo, ano, carroceria, equipamento, rede, ID CAN hexadecimal, DLC, significado, unidades/escala, condições, fonte e permissão. Classifique: observado, publicado, inferido ou simulado. Apenas leitura passiva no veículo; sem injeção CAN, contorno de proteções, divulgação de VIN, credenciais ou dados não autorizados.

## 中文

欢迎参与！您可以使用中文或任何其他语言提交资料。本项目欢迎所有 W211/S211 车型的研究，包括暂缓或曾被排除的功能：数字仪表盘、原厂仪表及警告、诊断和网关、CAN-B/C、电源及休眠、扩展显示、CarPlay/MOST/COMAND、授权的远程及舒适功能、被动 CAN 记录及台架仿真。详细研究范围如下（研究不等于批准实施）：

- 数字仪表：车速、发动机转速、燃油、冷却液温度、挡位及变速箱模式、定速巡航状态与设定车速、总里程、小计里程、真实里程保护、单位与格式。
- 原厂警告与状态：ABS、ESP、BAS、SBC/制动、SRS、AIRMATIC、电池/充电、胎压警告及各轮胎压力、警告文字和声音、转向灯/危险警告灯/远光灯、照明/亮度、车门/发动机舱盖/电动尾门。
- 可靠性：点火/钥匙、唤醒休眠、功耗、启动关机、陈旧或无效数据、故障安全及恢复、保留原厂电子模块及诊断、可逆安装、外壳光学、昼夜可读性、网关和模拟信号转 CAN。
- 扩展显示：奔驰/AMG 主题、车外温度/时钟、油耗/续航、ASSYST PLUS、电池电压、变速箱温度、悬架高度/模式、仪表导航与文字、方向盘/菜单按键配置、更新、车载诊断、HUD。
- 信息娱乐：CarPlay、流媒体、电话、Siri、SiriusXM、COMAND、原厂电话/导航、MOST 光纤、功放/扬声器、前后声道平衡、低音炮、麦克风、方向盘音频控制、CD/CDC、Android Auto、AirPlay、HDMI、方向盘改装及换挡拨片概念。
- 未来控制器：手机界面、远程监测和经授权的原厂支持接口，包括发动机启停、车锁、尾门、车窗、后视镜、照明、个性化配置、无钥匙进入/钥匙/NFC、空调/温度、定时或温度触发启动、电池/故障/安全提醒、远程诊断、移动网络/Wi-Fi、GPS/电子围栏、CAN 记录及自定义界面。仅限研究，保留原厂认证、安全联锁及防盗系统。
- CAN 与测试：CAN-B/C 标识符、DLC、位/字节布局、单位及比例、周期、有效性、拓扑、线束/连接器、模块/网关行为、合法共享的被动记录、DBC、技术文档、诊断实际值、同步双通道记录仪、可配置速率、容错及高速接口、可复用线束、仪表/网关台架、隔离仿真、离线回放、数据丢失和回归测试。注明年份、车身及配置。

请在 [Issues](../../issues) 提交发现或更正，在 [Discussions](../../discussions) 提问交流。注明车型、年份、车身形式、配置、网络、CAN ID（十六进制）、DLC、信号含义、单位/比例、测试条件、来源及发布许可。注明实测、已发表、推断或仿真。在车辆上仅允许被动读取；不得注入 CAN 报文、绕过安全保护或发布 VIN、凭据及未经授权的数据。

## 日本語



ようこそ！日本語を含むあらゆる言語での投稿を歓迎します。Mercedes-Benz W211 セダンおよび S211 ワゴンの全仕様が対象です。現在の優先課題だけでなく、延期・除外された機能も研究対象とします。研究への参加は実装や実車での能動的な試験を許可するものではありません。

- **デジタルメーター：** 車速、エンジン回転数、燃料残量、冷却水温、選択ギアと変速モード、クルーズコントロールの作動状態・設定速度、積算走行距離、トリップ距離、正確な走行距離の保持、単位・表示形式。
- **純正警告・状態：** ABS、ESP、BAS、SBC/ブレーキ、SRS、AIRMATIC、充電・バッテリー、その他警告、純正警告メッセージ・警告音、TPMS 警告と各タイヤ空気圧、方向指示器・ハザード・ハイビーム、外部照明・調光、ドア・ボンネット・電動テールゲートの状態。
- **信頼性・取り付け：** イグニッション/キー状態、ウェイク・スリープ、消費電力、起動・終了、古いデータや無効データの検出、フェイルセーフ・復旧、純正電子機器と診断機能の保持、原状復帰可能な取り付け、筐体・光学設計、昼夜の視認性、ゲートウェイとアナログ信号の CAN 変換。
- **追加表示：** Mercedes/AMG テーマ、外気温・時計、燃費・航続距離、ASSYST PLUS、バッテリー電圧、トランスミッション温度、車高・サスペンションモード、メーター内ナビゲーション・文字表示、ステアリング/メニュー操作の設定、更新、車載診断表示、HUD。
- **インフォテインメント：** CarPlay、音楽ストリーミング、通話、Siri、SiriusXM チューナー/アプリ、COMAND、純正電話・ナビ、MOST 光ファイバー、アンプ・スピーカー、フェーダー、サブウーファー、マイク、ステアリングの音響操作、CD/CDC、Android Auto、AirPlay、HDMI、ステアリング交換・パドルシフトの構想。
- **将来のコントローラー：** スマートフォン画面、遠隔監視、メーカーがサポートする認可済みのインターフェースによるエンジン始動・停止、ドアロック、テールゲート、窓、ミラー、照明、ユーザープロファイル、キーレスエントリー/キー/NFC、空調・温度、時刻/温度による始動、バッテリー・故障・セキュリティ通知、遠隔診断、モバイル通信/Wi-Fi、GPS/ジオフェンス、CAN 記録・独自表示操作画面。研究のみ。純正認証、安全インターロック、イモビライザーを維持します。
- **CAN・試験環境：** CAN-B/C ID、DLC、ビット・バイト配置、単位/スケーリング、更新周期、有効性、トポロジー、配線/コネクター、ECU・ゲートウェイ動作、合法的に共有できる受動ログ、DBC、技術資料、診断実測値、同期式2チャンネルロガー、可変通信速度、フォールトトレラントおよび高速 CAN インターフェース、再利用可能なハーネス、メーター/ゲートウェイのベンチ、隔離シミュレーション、オフライン再生、データ欠落・回帰試験。年式・車体形式・装備を明記してください。

**投稿方法：** 調査結果や訂正は [Issues](../../issues)、質問や交流は [Discussions](../../discussions) へ。車種・年式・車体形式、装備、ネットワーク、CAN ID（16進数）、DLC、信号の意味、単位・スケール、試験条件、出典、公開許可を記載してください。実測・公開資料・推定・シミュレーションの区別を明示してください。実車では受動的な読み取りのみ。CAN メッセージの注入、安全/盗難防止機能の回避、未許可の操作、VIN・認証情報・個人情報・公開権限のないデータの掲載は禁止します。技術用語と数値は英語版を基準に確認してください。

---

The German, Spanish, Chinese (Simplified), and Japanese guides cover the full research-topic inventory in condensed form; the other localized sections are introductory guides. Community corrections and more complete translations are welcome. No private project files or proprietary CAN data are published here.
