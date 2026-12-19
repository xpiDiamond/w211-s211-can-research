# Mercedes-Benz W211 / S211 CAN Research

International community research for Mercedes-Benz W211 sedans and S211 wagons, initially emphasizing the 2006 pre-facelift E500 4MATIC. All variants and languages are welcome. This is independent research, not an official Mercedes-Benz resource.

**Language / Sprache / Idioma / Langue / Język / Язык / Dil / Idioma / 语言:** [English](#english) · [Deutsch](#deutsch) · [Español](#español) · [Français](#français) · [Polski](#polski) · [Русский](#русский) · [Türkçe](#türkçe) · [Português](#português) · [中文](#中文)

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

欢迎参与！您可以使用中文或任何其他语言提交资料。本项目欢迎所有 W211/S211 车型的研究，包括暂缓或曾被排除的功能：数字仪表盘、原厂仪表及警告、诊断和网关、CAN-B/C、电源及休眠、扩展显示、CarPlay/MOST/COMAND、授权的远程及舒适功能、被动 CAN 记录及台架仿真。完整研究清单见英文部分。

请在 [Issues](../../issues) 提交发现或更正，在 [Discussions](../../discussions) 提问交流。注明车型、年份、车身形式、配置、网络、CAN ID（十六进制）、DLC、信号含义、单位/比例、测试条件、来源及发布许可。注明实测、已发表、推断或仿真。在车辆上仅允许被动读取；不得注入 CAN 报文、绕过安全保护或发布 VIN、凭据及未经授权的数据。

---

The German and Spanish guides cover the full research-topic inventory in condensed form; the other localized sections are introductory guides. Community corrections and more complete translations are welcome. No private project files or proprietary CAN data are published here.
