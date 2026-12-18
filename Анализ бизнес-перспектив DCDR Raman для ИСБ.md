# Бизнес-перспективы DCDR/Raman-анализа бинарных смесей аминокислот

## 1. Цель анализа

Определить, в какие прикладные, информационные и коммерческие цепочки может быть встроено исследование метода drop-coating deposition Raman spectroscopy (DCDR) для анализа бинарных смесей аминокислот с учётом профиля образовательной программы «Информационные системы бизнеса».

Анализ не предполагает, что текущая научная работа уже является готовым коммерческим продуктом. Она рассматривается как технологическая исходная точка, которая может стать одним из звеньев более крупной системы: от подготовки образца и регистрации спектра до аналитического результата, интеграции с лабораторной/производственной информационной системой и принятия бизнес-решения.

## 2. Основной вывод

Наиболее обоснованное направление развития работы — информационно-аналитическая система поддержки принятия решений для быстрого скрининга бинарных смесей аминокислот по данным Raman/DCDR.

Рекомендуемая цепочка:

> образец → DCDR/Raman-измерение → обработка спектра → оценка состава → оценка качества и применимости → LIMS/MES/QMS → решение пользователя

На первом этапе DCDR/Raman целесообразно позиционировать не как безусловную замену HPLC или LC-MS/MS, а как быстрый скрининговый слой. Подозрительные, критически важные или выходящие за область применимости образцы могут направляться на подтверждающий анализ.

Это позиционирование:

- сохраняет исходную научную тему;
- учитывает установленное в статье наличие ограничений метода;
- соответствует задачам анализа данных и систем поддержки принятия решений;
- допускает дальнейшее развитие в сторону машинного обучения, LIMS/MES-интеграции и PAT;
- не требует преждевременно заявлять регуляторную или промышленную готовность метода.

## 3. Исходная научная точка

### 3.1. Основной источник

Stumpf A. S. et al. **Quantitative analysis of binary amino acid mixtures via drop-coating deposition Raman spectroscopy: feasibility and limitations**. *Spectrochimica Acta Part A: Molecular and Biomolecular Spectroscopy*. 2026. Vol. 363. Article 128419. DOI: [10.1016/j.saa.2026.128419](https://doi.org/10.1016/j.saa.2026.128419).

### 3.2. Что даёт статья

Работа рассматривает:

- 20 протеиногенных L-аминокислот;
- бинарные смеси аминокислот;
- нанесение и высушивание микролитровой капли;
- регистрацию Raman-спектров в области высохшей капли;
- предварительную обработку спектров;
- линейное разложение спектра смеси по спектрам индивидуальных компонентов;
- оценку применимости метода к различным парам аминокислот.

### 3.3. Основной бизнес-релевантный результат статьи

Статья важна не только тем, что демонстрирует возможность анализа. Её ключевой прикладной тезис состоит в том, что применимость методики неодинакова для разных пар аминокислот. На результат влияют растворимость компонентов, их молекулярная подвижность, гидродинамические характеристики и распределение веществ при высыхании капли.

Следовательно, потенциальная информационная система должна выдавать не только оценку состава, но и:

- показатель качества результата;
- статус применимости метода;
- предупреждение о возможной систематической ошибке;
- причину ограниченной применимости;
- рекомендацию о необходимости подтверждающего анализа.

## 4. Связь с «Информационными системами бизнеса»

Работа может быть представлена как исследование информационно-аналитического модуля для лабораторного или производственного процесса.

### 4.1. Информационный контур

Система должна связывать:

1. сведения об образце;
2. параметры подготовки образца;
3. параметры измерения;
4. исходный спектр;
5. последовательность обработки;
6. версию аналитической модели;
7. рассчитанный состав;
8. показатель качества;
9. статус применимости;
10. предупреждения и рекомендации;
11. решение пользователя;
12. историю и аудит изменений.

### 4.2. Соответствие профилю

| Компетенция профиля | Реализация в работе |
|---|---|
| Анализ данных | Обработка и интерпретация спектров |
| Машинное обучение и хемометрика | Линейное разложение, классификация применимости, возможное развитие моделей |
| Системы поддержки принятия решений | Выдача результата вместе с качеством и ограничениями |
| Проектирование информационных систем | Структура данных, workflow, роли и интеграции |
| Внедрение IT-решений | Связь с LIMS/MES/QMS и лабораторным процессом |
| Пользовательские системы | Интерфейс исследователя/лаборанта и объяснение результата |

## 5. Потенциальные направления применения

### 5.1. Исследовательский скрининг и контрактный анализ

**Цепочка:**

> образец → DCDR/Raman → быстрая оценка → статус применимости → подтверждение HPLC/LC-MS/MS при необходимости

**Потенциальные заказчики:**

- исследовательские лаборатории;
- контрактные аналитические лаборатории;
- фармацевтические R&D-подразделения;
- биотехнологические компании;
- лаборатории контроля сырья.

**Ценность:**

- сокращение времени предварительного анализа;
- уменьшение числа образцов, направляемых на дорогой анализ;
- быстрый отбор образцов для дальнейшего исследования;
- накопление стандартизированных спектральных данных.

**Степень реалистичности:** наиболее высокая для первого пилота. Не требует немедленного доказательства пригодности метода для выпуска продукции.

### 5.2. Фармацевтический контроль сырья и качества

**Цепочка:**

> поступление сырья → идентификация/скрининг → информационная система лаборатории → решение о направлении на подтверждающий анализ или дальнейшее использование

**Потенциальные заказчики:**

- фармацевтические производители;
- QC-лаборатории;
- контрактные производители;
- поставщики аналитического оборудования;
- интеграторы LIMS и QMS.

**Ценность:** ускорение входного контроля и снижение нагрузки на лабораторию.

**Ограничение:** использование для выпуска или формального QC требует валидации метода, квалификации оборудования, контроля модели и целостности электронных данных.

### 5.3. Биопроцессинг и PAT

**Цепочка:**

> биореактор → Raman-измерение → модель концентраций → мониторинг процесса → MES/SCADA → управление подачей компонентов или стадией процесса

**Потенциальные заказчики:**

- биофармацевтические производства;
- CDMO/CMO;
- разработчики клеточных и микробиологических процессов;
- поставщики биореакторов;
- интеграторы PAT.

**Ценность:** получение более оперативной информации о процессе и поддержка управления критическими параметрами.

**Статус:** применение Raman в PAT подтверждено официальными отраслевыми источниками и продуктами поставщиков. Применимость именно DCDR к inline-процессу является гипотезой, требующей отдельной проверки: DCDR включает подготовку и высушивание капли, что может быть несовместимо с прямым inline-измерением.

### 5.4. Производство аминокислот и кормовых добавок

**Цепочка:**

> ферментация → контроль субстрата и продукта → очистка/кристаллизация → контроль партии → выпуск

или:

> приём сырья → смешивание → контроль однородности → оценка аминокислотного профиля → выпуск партии

**Потенциальные заказчики:**

- производители аминокислот;
- производители кормовых добавок;
- комбикормовые предприятия;
- производители премиксов;
- агрохолдинги с собственными лабораториями.

**Ценность:** ускорение промежуточного контроля и раннее выявление отклонений.

**Статус:** перспективная гипотеза, основанная на аналогии с Raman-PAT и спектроскопическим контролем пищевых и биотехнологических процессов. Публичный конкретный российский кейс внедрения DCDR для этого сценария не подтверждён.

### 5.5. Пищевые ингредиенты и аутентификация

**Цепочка:**

> сырьё/ингредиент → быстрый спектральный скрининг → выявление несоответствия → подтверждающий анализ → отчёт

**Потенциальные заказчики:**

- пищевые производители;
- производители белковых и аминокислотных ингредиентов;
- производители функционального питания;
- кормовые предприятия;
- контрактные лаборатории.

**Ценность:** быстрый отбор подозрительных образцов и снижение нагрузки на подтверждающий лабораторный анализ.

**Ограничение:** Raman/DCDR не следует автоматически позиционировать как метод, заменяющий HPLC или LC-MS/MS для официального подтверждения состава.

### 5.6. Программный модуль для Raman-оборудования

Возможный продукт — не самостоятельный спектрометр, а программный аналитический слой:

- загрузка спектров;
- preprocessing;
- расчёт состава;
- оценка применимости;
- управление библиотекой спектров;
- управление версиями моделей;
- интеграция с LIMS;
- автоматическое формирование отчёта.

Этот сценарий лучше всего соответствует ИСБ, поскольку переносит центр ценности с физического прибора на данные, алгоритмы, workflow и интеграцию.

## 6. Сравнение с альтернативными методами

| Метод | Основное преимущество | Основное ограничение | Предлагаемая роль |
|---|---|---|---|
| DCDR/Raman | Скорость, малый объём образца, потенциально простая регистрация | Влияние высыхания, ограниченная применимость, необходимость калибровки | Скрининг и аналитический модуль |
| Обычный Raman | Быстрый неразрушающий fingerprinting | Низкая чувствительность и перекрытие полос | Идентификация и мониторинг |
| SERS | Повышенная чувствительность | Нестабильность субстрата и конкурентная адсорбция | Специализированный исследовательский анализ |
| HPLC/UPLC | Высокая зрелость и количественная точность | Пробоподготовка, реагенты, время | Рутинный и референсный контроль |
| LC-MS/MS | Высокая чувствительность и селективность | Стоимость, сложность и квалификация персонала | Подтверждение сложных образцов |
| CE | Быстрое разделение и малый расход образца | Чувствительность к условиям метода | Специализированный подтверждающий анализ |
| FTIR/NIR | Очень быстрый анализ и автоматизация | Зависимость результата от калибровочной модели | At-line/inline-скрининг |
| Ионообменный анализатор | Высокая зрелость для стандартных аминокислот | Более длительный анализ и ограниченная гибкость | Референсный анализ |

Рекомендуемая архитектура — гибридная:

> DCDR/Raman как быстрый скрининговый слой + HPLC или LC-MS/MS как подтверждающий слой.

## 7. Регуляторные и метрологические ограничения

### 7.1. Исследовательский скрининг

Метод может использоваться для исследовательской классификации, сравнительного анализа и отбора образцов, если его результат не является единственным основанием регулируемого решения. При этом необходимо документировать назначение метода, ограничения, набор данных и область применимости.

### 7.2. Производственный и фармацевтический контроль

Для использования в QC или выпуске продукции необходимы:

- определённый intended use;
- референсный метод;
- валидация аналитической процедуры;
- квалификация прибора и ПО;
- контролируемая пробоподготовка;
- независимая проверка модели;
- управление версиями preprocessing и модели;
- правила обработки invalid/OOD-результатов;
- audit trail и целостность данных;
- контроль дрейфа и периодическая проверка модели;
- интеграция с LIMS/MES/QMS.

Особый риск DCDR — воспроизводимость всего процесса «нанесение капли → высушивание → выбор области измерения → регистрация», а не только воспроизводимость спектрометра.

## 8. Возможные бизнес-модели

1. **Программный модуль к существующему Raman-оборудованию.** Клиент использует имеющийся прибор, а покупает обработку, модели и интеграцию.
2. **Лабораторная услуга.** Контрактная лаборатория выполняет анализ по модели laboratory-as-a-service.
3. **Система «скрининг + подтверждение».** Быстрый DCDR/Raman-анализ определяет, какие образцы требуют HPLC или LC-MS/MS.
4. **OEM/white-label-модуль.** Алгоритм или библиотека спектров встраивается производителем оборудования.
5. **Платформа управления спектральными данными.** Ценность создаётся за счёт хранения, версионирования, контроля применимости, аудита и интеграций.
6. **Проектное внедрение.** Разработка методики, сбор данных, настройка модели, интеграция и обучение персонала.

## 9. Информационная архитектура потенциального решения

### 9.1. Основные сущности

- образец;
- партия;
- компонент;
- бинарная смесь;
- параметры приготовления;
- измерение;
- прибор;
- исходный спектр;
- обработанный спектр;
- preprocessing pipeline;
- аналитическая модель;
- результат оценки состава;
- показатель качества;
- статус применимости;
- причина ограничения;
- подтверждающий анализ;
- пользователь;
- версия и audit trail.

### 9.2. Минимальный набор полей результата

- идентификатор образца;
- состав смеси;
- рассчитанные доли компонентов;
- показатель качества подгонки;
- оценка ошибки;
- статус применимости;
- область применимости;
- причина предупреждения;
- рекомендация о дополнительном анализе;
- идентификатор модели и её версии;
- ссылка на исходный спектр;
- дата и оператор;
- признак ручного изменения;
- связь с подтверждающим методом.

## 10. Источники

### 10.1. Исходная статья и научный контекст

1. Stumpf A. S. et al. *Quantitative analysis of binary amino acid mixtures via drop-coating deposition Raman spectroscopy: feasibility and limitations*. *Spectrochimica Acta Part A: Molecular and Biomolecular Spectroscopy*. 2026. Vol. 363. Article 128419. DOI: [10.1016/j.saa.2026.128419](https://doi.org/10.1016/j.saa.2026.128419).
2. Ranc V., Chaloupková Z. *Perspectives of DCDR-GERS in the analysis of amino acids*. *Analyst*. 2020. DOI: [10.1039/D0AN01564D](https://doi.org/10.1039/D0AN01564D).
3. Nabiev I. R. et al. *Surface-enhanced Raman spectra of aromatic amino acids and proteins adsorbed by silver hydrosols*. *Journal of Raman Spectroscopy*. 1983. DOI: [10.1002/jrs.1250140604](https://doi.org/10.1002/jrs.1250140604).
4. *Rapid Surface-Enhanced Raman Scattering Imaging and Deep Learning for Highly Sensitive Discrimination of Amino Acids and Peptides*. DOI: [10.1021/acs.jpcc.4c02246](https://doi.org/10.1021/acs.jpcc.4c02246).
5. *Reaction-Modulated Surface-Enhanced Raman Scattering Strategy for Stereoselective Differentiation and Identification of Amino Acids*. DOI: [10.1021/acs.analchem.4c01519](https://doi.org/10.1021/acs.analchem.4c01519).
6. *Quinine-Fabricated Surface-Enhanced Raman Spectroscopy Chiral Sensing Platform Enables Simultaneous Enantioselective Discrimination and Identification of Aliphatic Amino Acids*. DOI: [10.1021/acs.analchem.2c04839](https://doi.org/10.1021/acs.analchem.2c04839).
7. *Insights into thiram fungicide: A comparative study of solution and solid phases through Raman, DCDR, and SERS measurements and DFT simulations*. *Journal of Raman Spectroscopy*. 2023. Vol. 54. P. 950–965. DOI: [10.1002/jrs.6581](https://doi.org/10.1002/jrs.6581).

### 10.2. Сра��нительные аналитические методы

8. *Amino acid analysis by HPLC: Optimized conditions for chromatography of phenylthiocarbamyl derivatives*. DOI: [10.1016/0003-2697(86)90010-2](https://doi.org/10.1016/0003-2697(86)90010-2).
9. *The Analysis of Amino Acids Using Precolumn Derivatization, HPLC, and Electrochemical Detection*. DOI: [10.1385/1-59259-047-0:055](https://doi.org/10.1385/1-59259-047-0:055).
10. *Amino Acid Analysis by o-Phthaldialdehyde Precolumn Derivatization and Reverse-Phase HPLC*. DOI: [10.1007/978-1-59259-436-8_5](https://doi.org/10.1007/978-1-59259-436-8_5).
11. *A rapid hydrolysis method and DABS-Cl derivatization for complete amino acid analysis of octreotide acetate by reversed phase HPLC*. DOI: [10.1007/s00726-015-1999-9](https://doi.org/10.1007/s00726-015-1999-9).
12. *Urinary amino acid analysis: A comparison of iTRAQ-LC-MS/MS, GC-MS, and amino acid analyzer*. DOI: [10.1016/j.jchromb.2009.05.019](https://doi.org/10.1016/j.jchromb.2009.05.019).
13. *Development of Precolumn Derivatization–LC/MS for Amino-Acid-Focused Metabolomics*. DOI: [10.15583/jpchrom.2020.023](https://doi.org/10.15583/jpchrom.2020.023).
14. *A Universal HPLC-MS Method to Determine the Stereochemistry of Common and Unusual Amino Acids*. DOI: [10.1007/978-1-4939-9639-1_20](https://doi.org/10.1007/978-1-4939-9639-1_20).
15. *High-Throughput LC-MS/MS Method for Chiral Amino Acid Analysis Without Derivatization*. DOI: [10.1007/978-1-4939-9639-1_19](https://doi.org/10.1007/978-1-4939-9639-1_19).
16. Smith J. T. *Recent advancements in amino acid analysis using capillary electrophoresis*. *Electrophoresis*. 1999. DOI: [10.1002/(SICI)1522-2683(19991001)20:15/16<3078::AID-ELPS3078>3.0.CO;2-J](https://doi.org/10.1002/(SICI)1522-2683(19991001)20:15/16%3C3078::AID-ELPS3078%3E3.0.CO;2-J).
17. *Recent advances in amino acid analysis by capillary electrophoresis*. DOI: [10.1002/elps.200305692](https://doi.org/10.1002/elps.200305692).
18. *Recent advances in amino acid analysis by capillary electrophoresis*. DOI: [10.1002/elps.200500512](https://doi.org/10.1002/elps.200500512).
19. *Recent advances in amino acid analysis by capillary electrophoresis*. DOI: [10.1002/elps.201100360](https://doi.org/10.1002/elps.201100360).
20. *Recent advances in amino acid analysis by capillary electromigration methods, 2013–2015*. DOI: [10.1002/elps.201500302](https://doi.org/10.1002/elps.201500302).
21. *In-capillary derivatization and analysis of amino acids by CE with laser-induced fluorescence detection*. DOI: [10.1002/1522-2683(200207)23:14<2333::AID-ELPS2333>3.0.CO;2-5](https://doi.org/10.1002/1522-2683%28200207%2923%3A14%3C2333::AID-ELPS2333%3E3.0.CO;2-5).
22. *Rapid analysis of taurine in energy drinks using amino acid analyzer and Fourier transform infrared (FTIR) spectroscopy as basis for toxicological evaluation*. DOI: [10.1007/s00726-006-0449-0](https://doi.org/10.1007/s00726-006-0449-0).
23. *Novel NIR Spectroscopy Correlation Approach to Amino Acid Analysis of Soybean Proteins for Composition Improvements*. DOI: [10.1038/npre.2011.6231.1](https://doi.org/10.1038/npre.2011.6231.1).
24. *Simultaneous determination of amino acid mixtures in cereal by using terahertz time domain spectroscopy and chemometrics*. DOI: [10.1016/j.chemolab.2017.03.001](https://doi.org/10.1016/j.chemolab.2017.03.001).

### 10.3. Регуляторные, метрологические и официальные источники

25. ICH. **Q2(R2) Validation of Analytical Procedures**. Официальная страница: [https://www.ich.org/page/quality-guidelines](https://www.ich.org/page/quality-guidelines).
26. ICH. **Q14 Analytical Procedure Development**. Официальная страница: [https://www.ich.org/page/quality-guidelines](https://www.ich.org/page/quality-guidelines).
27. FDA. **Guidance for Industry: PAT — A Framework for Innovative Pharmaceutical Development, Manufacturing, and Quality Assurance**. [https://www.fda.gov/media/71012/download](https://www.fda.gov/media/71012/download).
28. ICH. **Q8(R2) Pharmaceutical Development**. [https://database.ich.org/sites/default/files/Q8_R2_Guideline.pdf](https://database.ich.org/sites/default/files/Q8_R2_Guideline.pdf).
29. ICH. **Q10 Pharmaceutical Quality System**. [https://database.ich.org/sites/default/files/Q10_Guideline.pdf](https://database.ich.org/sites/default/files/Q10_Guideline.pdf).
30. eCFR. **21 CFR Part 11 — Electronic Records; Electronic Signatures**. [https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11).
31. FDA. **Data Integrity and Compliance With Drug CGMP: Questions and Answers**. [https://www.fda.gov/drugs/pharmaceutical-quality-resources/data-integrity-and-compliance-drug-cGMP-questions-and-answers](https://www.fda.gov/drugs/pharmaceutical-quality-resources/data-integrity-and-compliance-drug-cGMP-questions-and-answers).
32. EMA. **Scientific guidelines for human medicines**. [https://www.ema.europa.eu/en/human-regulatory-overview/research-development/scientific-guidelines-human-medicines](https://www.ema.europa.eu/en/human-regulatory-overview/research-development/scientific-guidelines-human-medicines).
33. USP. **General Chapter <1220> Analytical Procedure Life Cycle**. Официальный портал: [https://www.usp.org/](https://www.usp.org/).
34. USP. **General Chapter <1058> Analytical Instrument Qualification**. Официальный портал: [https://www.usp.org/](https://www.usp.org/).
35. JCGM. **International Vocabulary of Metrology (VIM), JCGM 200:2012**. [https://www.bipm.org/en/publications/guides/vim](https://www.bipm.org/en/publications/guides/vim).
36. JCGM. **Evaluation of Measurement Data — Guide to the Expression of Uncertainty in Measurement (GUM), JCGM 100:2008**. [https://www.bipm.org/en/publications/guides/gum](https://www.bipm.org/en/publications/guides/gum).
37. ISO. **ISO/IEC 17025:2017 General requirements for the competence of testing and calibration laboratories**. [https://www.iso.org/standard/66912.html](https://www.iso.org/standard/66912.html).

### 10.4. Патентные источники

38. Google Patents. **US10914682B2 — Multifocal hyperspectral Raman system and methods for imaging of materials**. [https://patents.google.com/patent/US10914682B2/en](https://patents.google.com/patent/US10914682B2/en).
39. Google Patents. **US10006922B2 — Raman spectroscopy for detection of glycated analytes**. [https://patents.google.com/patent/US10006922B2/en](https://patents.google.com/patent/US10006922B2/en).
40. Google Patents. **AU2019232890B2 — System and method for serum based cancer detection**. [https://patents.google.com/patent/AU2019232890B2/en](https://patents.google.com/patent/AU2019232890B2/en).
41. Google Patents. **Patent search**. [https://patents.google.com/](https://patents.google.com/).
42. Espacenet. [https://worldwide.espacenet.com/](https://worldwide.espacenet.com/).
43. WIPO PATENTSCOPE. [https://patentscope.wipo.int/](https://patentscope.wipo.int/).
44. ФИПС/Роспатент. [https://new.fips.ru/](https://new.fips.ru/).

### 10.5. Отраслевые и продуктовые источники

45. FDA. **Process Analytical Technology guidance documents**. [https://www.fda.gov/drugs/pharmaceutical-quality-resources/process-analytical-technology-pat-guidance-documents](https://www.fda.gov/drugs/pharmaceutical-quality-resources/process-analytical-technology-pat-guidance-documents).
46. Sartorius. **Официальный сайт и решения Raman/PAT для биопроцессинга**. [https://www.sartorius.com/](https://www.sartorius.com/).
47. Thermo Fisher Scientific. **Raman spectroscopy and process analytics**. [https://www.thermofisher.com/order/catalog/product/IQLAADGABFFAGFMAMZ](https://www.thermofisher.com/order/catalog/product/IQLAADGABFFAGFMAMZ).
48. LabWare. **LabWare LIMS**. [https://www.labware.com/lims](https://www.labware.com/lims).
49. SGS. **Raman spectroscopy services**. [https://www.sgs.com/en/services/raman-spectroscopy](https://www.sgs.com/en/services/raman-spectroscopy).
50. Eurofins. **Food authenticity testing**. [https://www.eurofins.com/food-testing/food-authenticity/](https://www.eurofins.com/food-testing/food-authenticity/).
51. Renishaw. **Raman spectroscopy**. [https://www.renishaw.com/en/raman-spectroscopy--2134](https://www.renishaw.com/en/raman-spectroscopy--2134).
52. Metrohm. **Raman spectroscopy**. [https://www.metrohm.com/en/products/raman-spectroscopy](https://www.metrohm.com/en/products/raman-spectroscopy).
53. Bruker. **Raman spectrometers**. [https://www.bruker.com/en/products-and-solutions/infrared-and-raman/raman-spectrometers.html](https://www.bruker.com/en/products-and-solutions/infrared-and-raman/raman-spectrometers.html).
54. Единая информационная система в сфере закупок. [https://zakupki.gov.ru](https://zakupki.gov.ru).
55. РосТендер — поисковый агрегатор закупок. [https://rostender.info](https://rostender.info).

## 11. Ограничения проведённого анализа

1. По открытым источникам не подтверждён конкретный российский промышленный кейс внедрения именно DCDR для анализа аминокислот.
2. Публичные страницы поставщиков подтверждают наличие продуктов и направлений, но не являются независимым доказательством ROI или универсальной аналитической точности.
3. Публикации о Raman, SERS, NIR или PAT в целом не доказывают автоматически применимость именно DCDR к конкретным бинарным смесям.
4. Наличие патента не доказывает наличие продаж, внедрения или экономической успешности.
5. Для оценки ROI нужны реальные данные клиента: число образцов, текущая стоимость анализа, время процесса, стоимость ошибки и цена внедрения.
6. Для окончательного FTO требуется патентный анализ по конкретной конфигурации продукта, формуле действующих пунктов, юрисдикциям и статусу патентных семейств.

## 12. Приоритетные следующие шаги

1. Сформировать воспроизводимый набор спектров и метаданных.
2. Определить формальный критерий применимости метода к паре аминокислот.
3. Проверить результаты на независимых образцах и сопоставить их с HPLC или другим референсным методом.
4. Спроектировать информационную модель образца, спектра, обработки и результата.
5. Создать прототип аналитического модуля с версиями моделей и предупреждениями об ограничениях.
6. Проверить возможность интеграции с LIMS на уровне обмена данными и workflow.
7. Провести интервью с лабораториями, производителями оборудования и интеграторами.
8. Выбрать один пилотный сегмент: исследовательский скрининг, контрактная лаборатория или фармацевтический контроль сырья.
9. Рассчитать экономику конкретного сценария на основе фактических или явно заданных диапазонов.
10. Определить показатели пилота: время анализа, стоимость результата, доля образцов, направленных на подтверждение, ошибка оценки и число отклонённых/невалидных результатов.
