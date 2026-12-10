# DHG601 Capstone Project Proposal

## The Four-Digit Code: Chinese Telegraphy and the Making of Machine-Readable Chinese, 1870–1949

**Liu Chenyang (individual)**  
**Supervisor: Prof. Bo An**  
**11 December 2026**

---

## Abstract

The four-digit Chinese telegraph code, devised in 1870 and printed in the first Chinese telegraph codebook of 1871, was the first system that made Chinese characters routinely machine-readable. This project studies the codebook as an epistemic infrastructure: a paper grid of ten thousand numbered slots that allowed Chinese to travel by wire, while also standardizing what Chinese could be transmitted. Drawing on surviving copies of the 1871 *Dianbao shuji* 电报书籍, Viguier's 1873 *Dianbao xinshu* 电报新书, later Qing and Republican codebooks, telegraph administration records, company maps, and a pilot corpus of telegrams, it asks how the code was made, how it circulated between Copenhagen, Shanghai, Hong Kong, and the Chinese state, and what it did to the language. The digital component is a public web application, *The Four-Digit Code*, with an encoder/decoder, a comparative codebook edition, a visual "code space" of all ten thousand slots, a map of the telegraph network, a 2.5D telegraph office simulation, and a searchable corpus of decoded telegrams. A companion dataset will record character–code mappings across editions, stations and lines, tariffs, and telegram metadata. The dissertation argues that machine-readable Chinese did not begin with the computer but with the telegraph, and that the codebook's four-digit grid is a forgotten ancestor of later encoding standards and input methods.

---

## 1. Research Questions

1. **Encoding.** How did the four-digit code transform Chinese into a machine-readable form, and what did it include, standardize, or exclude?
2. **Circulation.** Who produced the code, for which users, and how did codebooks circulate among the Great Northern Telegraph Company, the Chinese Telegraph Administration, and merchants in Shanghai and Hong Kong?
3. **Change over time.** How did the codebook change across editions—1871, 1873, the 1880s expansions, and the Republican-era Chinese Commercial Code—and what do those changes reveal about commerce, administration, and the standardization of Chinese?
4. **Use.** What does a decoded corpus of telegrams reveal about telegraphic Chinese, routing, cost, and the geography of communication?

---

## 2. Argument and Significance

The telegraph code is usually treated as a technical curiosity: a four-digit number for each character, still visible in old telegrams and commercial documents. This project argues that it was something larger—an **epistemic infrastructure** that reshaped how Chinese could be imagined, stored, and transmitted.

Three claims follow. First, the code was not a neutral technical fix but a **compromise among commerce, empire, and language**. It preserved the identity of the character, unlike romanization, but it sacrificed context, variant forms, and dialect; it made Chinese transmissible only by turning it into a finite list of ten thousand slots. Second, the code was **global**: a Danish astronomer's scheme, a French customs officer's practical codebook, a Chinese state telegraph administration, and British and Danish cable companies all competed to define the standard. Third, the code **prefigured** later encoding systems. The four-digit grid is a direct ancestor of the Chinese Commercial Code and a cousin of Unicode and Chinese input methods. The familiar story of "Chinese and the computer" begins here, in the telegraph office, not in the 1980s.

The project is significant in three ways. Historically, it offers the first study of the codebook as a material and bureaucratic object, rather than as a technical appendix to telegraph history. Methodologically, it demonstrates how a digital edition and a comparative database can make the codebook's structure—its gaps, additions, and re-codings—visible at scale. Publicly, it turns a forgotten infrastructure into an experience: a visitor can type Chinese, watch it become four digits, hear it in Morse, and follow it across the cable network.

---

## 3. Literature Review

The project sits at the intersection of three bodies of scholarship.

**Telegraphy and global infrastructure.** The classical literature treats the telegraph as the first global information network. Standage's *Victorian Internet* (1998) and Headrick's *Invisible Weapon* (1991) establish the cable's imperial and commercial logic. Chinese-language scholarship has reconstructed the late Qing telegraph administration: Xia Weiqi's *Wan Qing dianbao jianshe yu shehui bianqian* (2012) is the most detailed study of wired telegraphy, its financing, and its social reception. This literature explains why the network was built, but it says little about how Chinese was actually encoded.

**Chinese script and technology.** Jing Tsu's *Kingdom of Characters* (2022) and Thomas Mullaney's *The Chinese Typewriter* (2017) and *The Chinese Computer* (2024) have transformed the study of Chinese as a technological problem. They show that Chinese modernity involved a long struggle to make the script compatible with machines—typewriters, telegraphs, computers. Tsu discusses the telegraph code, but briefly; Mullaney focuses on the typewriter and the computer. Neither offers a sustained, source-based study of the codebook itself.

**Codebook studies.** The 1871 *Dianbao shuji* survives in only two copies; one is in the Danish National Archives, and one returned to the Shanghai Telecom Museum in 2015. Carsten Boyer Thøgersen and Hans Jørgen Hinrup's study of the codebook's origin (2015) is the essential starting point, and the Fudan–European China Studies Centre's repatriation project has made the object visible again. But this scholarship is bibliographic and narrative; it does not compare editions at scale, map the network, or analyze a corpus of telegrams.

The gap, then, is clear: **no digital edition or comparative database of the Chinese telegraph codebooks exists, and no study treats the codebook as an infrastructure that shaped what Chinese could say.** This project fills that gap.

---

## 4. Primary Sources

**Codebooks and editions**
- *Dianbao shuji* 电报书籍 (1871), Shanghai Telecom Museum; Danish National Archives (Copenhagen).
- Viguier's *Dianbao xinshu* 电报新书 (1873), and later editions.
- Zheng Guanying 郑观应, *Sima dianbao xinbian* 四码电报新编, in *Zheng Guanying ji* 郑观应集, edited by Xia Dongyuan (Shanghai: Shanghai renmin chubanshe, 1982–1988).
- Republican-era Chinese Commercial Code tables.

**Archives and records**
- Chinese Telegraph Administration (中国电报总局) records; Qing Palace telegraph files (清宫电报档), First Historical Archives of China.
- Sheng Xuanhuai Archive (盛宣怀档案), Shanghai Library.
- Great Northern Telegraph Company (Store Nordiske Telegraf-Selskab) maps and reports, Danish National Archives.

**Newspapers and maps**
- *Shenbao* 申报 (1872–1949) and *North-China Herald*, for telegraph news, advertisements, tariffs, and accidents.
- Historical maps of the Shanghai–Hong Kong–Europe cable route; company route maps; Chinese telegraph line maps.

**Technical and reference sources**
- Unicode Consortium, *Unihan Database* (for the modern code table and character alignment).
- Published selections of Qing and Republican telegrams, where available, for the pilot corpus.

**Access note.** The original 1871 codebook is rare; where photographic surrogates or published facsimiles are unavailable, the project will reconstruct the code table from the modern Chinese Commercial Code and the published descriptions, and will state the reconstruction in the methods. The digital simulator does not depend on the original images.

---

## 5. Methodology

The project combines source criticism, database construction, spatial analysis, and a public digital interface. The digital component is integral: it is the instrument through which the codebook's structure is analyzed and the means through which the argument is presented.

**5.1 Version comparison.** I will transcribe the code tables of the 1871, 1873, and later editions into a relational database. Each character becomes a record with its code in each edition, radical, stroke count, and notes. Alignment will identify additions, deletions, and re-codings. Prefaces, errata, and page layout will be treated as evidence of the codebook's intended users and its compromises.

**5.2 Code-space analysis.** The codebook is literally a database: ten thousand slots, ordered by radical and stroke. I will visualize the full code space as a 100 × 100 grid, colored by radical and frequency, with gaps left blank. A time slider will show when slots were filled. This analysis makes visible what the codebook could not say—the characters it omitted, the slots it reserved, the regions of the grid that remained empty.

**5.3 Network reconstruction.** From company maps, telegraph administration reports, and newspapers, I will build a dataset of stations, lines, and tariffs (approximately thirty stations and ten routes for the pilot). A map will show the Shanghai–Hong Kong–Singapore–Suez–Europe corridor and the Chinese land lines. Route animations will estimate travel time and cost for a sample message.

**5.4 Corpus decoding.** I will assemble a pilot corpus of 50–100 telegrams with Chinese transcriptions, drawn from published selections of the Sheng Xuanhuai and Qing Palace files. I will decode them, measure code frequency, classify topics, and compare telegraphic style with ordinary prose. Even a small corpus can show how the code shaped compression, abbreviation, and error.

**5.5 Digital interface.** The public web application will have five modes: (1) encode/decode, with edition switching; (2) codebook explorer, with page images and transcription; (3) code space; (4) network map; (5) telegraph office simulation. The stack will be React/Next.js, MapLibre, D3, SQLite/PostGIS, and the Web Audio API. The code and data will be documented on GitHub.

**5.6 Evaluation.** The decoder will be tested against published telegram transcriptions; I will report accuracy, coverage, and failure cases. The interface will be user-tested with historians and students. The thesis will discuss the limits of reconstruction and the difference between the codebook's ideal and its use.

---

## 6. Digital Outputs

1. **Web application, *The Four-Digit Code***: encoder/decoder, comparative codebook, code space, network map, telegraph office, corpus.
2. **Dataset**: character–code mappings across editions (CSV/JSON), stations and lines (GeoJSON), tariffs, telegram metadata.
3. **Digital edition**: 30–50 pages of the codebook with images and transcription (IIIF/TEI), if permissions allow; otherwise a complete code-table browser.
4. **API and documentation**: for reuse by historians and developers.
5. **Public demonstration**: a three-minute demo video and a short talk.

---

## 7. Chapter Outline

1. **Introduction** (600 words): the forgotten code; questions; argument; method.
2. **Before the code** (700): Chinese and telegraphy; the problem of transmitting a script; early experiments.
3. **1870–1873: two codebooks, three empires** (900): Schjellerup, Viguier, the Great Northern Telegraph Company, the Shanghai–Hong Kong line; the priority dispute.
4. **The codebook as a database** (1,000): four digits, ten thousand slots, radical/stroke order, gaps, expansions.
5. **The code in use** (1,000): network, tariffs, telegraphic Chinese, errors, the clerk's labor; the pilot corpus.
6. **Afterlife** (700): Chinese Commercial Code, Republican and PRC codebooks, Unicode, input methods.
7. **Conclusion** (400): machine-readable Chinese began in the telegraph office.

---

## 8. Work Plan

| Period | Work |
|---|---|
| December 2026 | Source audit; code table; pilot corpus; proposal |
| January 2027 | Codebook transcription and comparison; network data; wireframes |
| February 2027 | Encoder/decoder; codebook explorer |
| March 2027 | Code space; network map; telegraph office; corpus |
| April 2027 | User testing; analysis; chapters 3–5 |
| May 2027 | Final writing; website polish; submission |

---

## Bibliography

Headrick, Daniel R. *The Invisible Weapon: Telecommunications and International Politics, 1851–1945*. New York: Oxford University Press, 1991.

Mullaney, Thomas S. *The Chinese Typewriter: A History*. Cambridge, MA: MIT Press, 2017.

Mullaney, Thomas S. *The Chinese Computer: A Global History of the Information Age*. Cambridge, MA: MIT Press, 2024.

Standage, Tom. *The Victorian Internet: The Remarkable Story of the Telegraph and the Nineteenth Century's On-line Pioneers*. New York: Walker, 1998.

Thøgersen, Carsten Boyer, and Hans Jørgen Hinrup. "The Origin of the 1871 Chinese Telegraphic Code Book." In *Shoubu Zhongwen dianma shu: ji Da Bei Dianbao Gongsi 1871 nian chuban de "Dianbao shuji"* 首部中文电码书——记大北电报公司1871年出版的《电报书籍》 [The First Chinese Telegraph Codebook: The Great Northern Telegraph Company's 1871 *Telegraph Book*]. Copenhagen: Copenhagen Business Confucius Institute, 2015.

Tsu, Jing. *Kingdom of Characters: The Language Revolution That Made China Modern*. New York: Riverhead Books, 2022.

Xia, Weiqi 夏维奇. *Wan Qing dianbao jianshe yu shehui bianqian: yi youxian dianbao wei kaocha zhongxin* 晚清电报建设与社会变迁：以有线电报为考察中心 [Telegraph Construction and Social Change in the Late Qing: A Study Centered on Wired Telegraphy]. Beijing: Renmin chubanshe, 2012.

Zheng, Guanying 郑观应. *Zheng Guanying ji* 郑观应集 [Collected Works of Zheng Guanying]. Edited by Xia Dongyuan 夏东元. 2 vols. Shanghai: Shanghai renmin chubanshe, 1982–1988.

**Archives and primary collections**

Danish National Archives. *Store Nordiske Telegraf-Selskab* Records. Copenhagen.

First Historical Archives of China 中国第一历史档案馆. *Qinggong dianbao dang* 清宫电报档 [Qing Palace Telegraph Files]. Beijing.

Shanghai Library 上海图书馆. *Sheng Xuanhuai dang'an* 盛宣怀档案 [Sheng Xuanhuai Archive]. Shanghai.

Shanghai Telecom Museum 上海电信博物馆. *Dianbao shuji* 电报书籍 [Telegraph Book]. 1871.

**Newspapers and reference works**

*North-China Herald*. Shanghai, 1850–1941.

*Shenbao* 申报. Shanghai, 1872–1949.

Unicode Consortium. *Unihan Database*. https://www.unicode.org/charts/unihan.html.

Fudan Development Institute. "Dianmai bainian Zhongwen dianbao dianma shu yijiao Zhongguo" 丹麦百年中文电报电码书移交中国 [A century-old Danish Chinese telegraph codebook returned to China]. May 15, 2015. https://fddi.fudan.edu.cn/.
