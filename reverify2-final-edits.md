# Tau Bounty 01 v3 — sintesis reverifikasi 2: temuan, keputusan, edit persis

Editor sintesis, 16 Desember 2026 malam; sweep6 17 Desember 2026. Tidak ada post/edit GitHub. Laporan Indonesian; teks edit English.
Sumber: lima laporan `reverify2-1..5`, dua sweep v3 (`reverify2-sweep-design/evidence`), sweep2 design
(`reverify2-sweep2-design`, enam (a)), sweep3 (`reverify2-sweep3`, dua (a)), sweep4
(`reverify2-sweep4`, dua (a)), sweep5 (`reverify2-sweep5`, satu (a)), sweep6 (`reverify2-sweep6`, satu (a)), teks v2, clone lokal tau-testnet `920e551` (dicek ulang sendiri:
`_step`/`_stops_apply`, `FeeRuleError` propagate di fee query transaksi, branch transaksi dibuang saat
reject, urutan `_release_due_retractables` → `_release_rule_changes` → supply → transitions, cap amount transfer
admission vs apply (`sendtx` `_validate_tau_bv_range`, `tau_defs` "pure admission tightening",
`tx_checks.check_transfer` <2^256, approval/retractable `1..MAX_TRANSFER_VALUE` di validator bersama), id
approval/retractable/`compute_tx_hash` semua 32 byte, `faucet.spendable`; sweep4: `check_transfer`
96 hex campuran + signature atas byte + kredit string mentah `engine.py:2071` vs parser approval/
rule-change ternormalisasi dan retractable lowercase, dan gerbang `_execute_fee_era_transfer`
(shared `_step`/`FeeRuleError` propagate → `o5` shared/clause → saldo → staging kredit terakhir);
sweep5: `_parent_bal` (`engine.py:1500`) dan `_since_last_transfer` (`engine.py:1559`) membaca string
apa adanya, string tanpa record mendapat grant pending (`faucet.py:42-56`) / sentinel never-sent, stamp
main ke string (`engine.py:3288`), hanya `clause_for` yang me-lowercase sendiri
(`rule_offers.py:488`), beneficiary fee lowercase atau proposer (`governance.py:144-166`);
sweep6: pubkey beneficiary governance wajib lowercase, tetapi default `fee_beneficiary or
proposer_pubkey` dikredit string header mentah (`engine.py:3189-3197`, pemanggil
`block.header.proposer_pubkey` di `engine.py:903`), canonical bytes/tanda tangan atas byte
(`block.py:90`, `engine.py:790`), cek validator set/stake me-lowercase dulu
(`engine.py:652,710`), `canonicalize_proposer_yid` hanya umpan Tau (`serialization.py:72-88`)).

## Total

| teks | v2 | v3 lokal | net | margin ke 65.000 |
|---|---:|---:|---:|---:|
| design | 64,798 | 64,966 | +168 | 34 |
| record | 64,335 | 64,847 | +512 | 153 |

Karakter = `len()` Python atas teks Unicode (bukan byte). Design live identik v2, jadi edit design
berlaku apa adanya ke live. Record live 64.337 (+2 dari lokal; 4 blank line hilang, 2 spasi tambahan
sebelum `|` penutup baris leg `o5`, 4 blank line tambahan di driver): **tidak ada edit yang menyentuh
blank line atau driver**; R05 menyentuh baris leg `o5` tetapi substring lamanya berhenti sebelum
`; at most 8 registration probes`, jadi 2 spasi live di ujung baris tidak ikut dan substring tetap
unik di live. Record live sesudah edit = v3 lokal +2 = 64,849, margin 151.
Semua teks lama di bawah diverifikasi programatik unik tepat 1x di file v2-nya; file v3 dihasilkan
dengan menerapkan persis daftar ini (bukan ditulis ulang), jumlah baris tidak berubah (117 / 813).
Sweep v3 (design 64.892 → 64.950, +58; record tetap 64.847) digabung ke daftar ini, bukan rantai:
dirty/reconstruct ke D01, konstanta ke D04, primary/term lebar ke D06, sisanya D39–D42 + R10.
Sweep2 design (64.950 → 64.985, +35; record `F` unstepped delta 0, tetap 64.847) juga digabung ke
daftar ini, bukan rantai: edit baru yang sebaris masuk entri lama baris itu (A5 ke D02, A4 ke D08,
A3-balances ke D11, A1-`F` ke D23, A6 ke D39 dengan kalimatnya diperluas, A2 ke D40, A3-committed
digabung dengan T-D1 menjadi D44), sisanya D43 (baris 69, belum ada edit) + R11 (record baris 99,
belum ada edit; tidak menyentuh blank line/driver).
Sweep3 (design 64.985 → 64.985, net 0: A1 +130, A2 +103, pangkasan -233; record tetap 64.847) juga
digabung, bukan rantai, dan sebaris digabung ke satu entri per baris yang disentuh: pangkasan baris 7 ke
D01; A1 + label single-hop + T-D3 lama menjadi D45 (baris 53 penuh); A2 + dua pangkasan narasi + T-D5/T-D16
lama menjadi D46 (baris 75); label fee kredit + T-D2 lama ke D42 (baris 81). Redaksi A2 usulan sweep3
(+102) diperketat +1 supaya build yang work-exhausted/wrapper error tidak hilang dari vonis dan refusal
pertama yang lolos recheck tidak ikut menggagalkan release: "build/probe work-exhausted/wrapper error or
a probe refused on recheck too". Total sesudah sweep3 tetap 64.985 (usulan sweep3 64.984), margin 15.
Sweep4 (design 64.985 → 64.982, net -3: A1 +133, A2 +100, pangkasan -236; record tetap 64.847) juga
digabung v2→final, bukan rantai, sebaris ke entri lama: A2 ke D45 (baris 53), pangkasan baris 7 ke D01,
baris 45 ke D06, baris 47 ke D08 (T-D27 lama ikut terserap), baris 57 ke D12; sisanya D47 (baris 33,
belum ada edit) + T-D29 (baris 25, belum ada edit). Dua redaksi usulan diperketat di dalam budget
(poin 15/16): A1 +14 dari usulan, A2 +8; kelima pangkasan persis -236. Total sesudah sweep4 design 64.982
(target ≤64.990), margin 18 ke 65.000.
Sweep5 (design 64.982 → 64.957, net -25: A1 +23, pangkasan -48; record tetap 64.847) juga digabung
v2→final, bukan rantai, sebaris ke entri lama: A1 ke D47 (baris 33), pangkasan baris 111 ke D23
(substring-nya diperluas sampai ujung baris, T-D15 lama ikut terserap, jadi baris 111 satu entri).
Koreksi dan pangkasan usulan dipakai persis, tanpa pengetatan (poin 17). Total sesudah sweep5
design 64.957, margin 43 ke 65.000.
Sweep6 (design 64.957 → 64.966, +9; record tetap 64.847) juga digabung v2→final, bukan rantai,
sebaris ke entri lama: A1 ke D47 (baris 33), tanpa entri baru dan tanpa pangkasan. Koreksi usulan
dipakai persis, tanpa pengetatan (poin 18). Total akhir design 64.966, margin 34 ke 65.000.

## Keputusan kebijakan (konflik antar laporan)

1. **Wake screening, refusal terkonfirmasi: dormant (laporan 4), bukan stops apply (laporan 1).**
   Refusal terkonfirmasi recheck full-width adalah verdict deterministik — main sendiri meng-hard-reject
   transaksi karenanya (`_stops_apply` hanya untuk error lokal) — jadi tidak ada alasan konsensus untuk
   menghentikan apply; dan wake wajib di-screen tiap blok, sehingga stops-apply berarti satu holding
   menghentikan rantai selamanya. Dormant memakai jalur yang sudah ada persis seperti fee tak
   terwakili (screened sekali, tanpa debit/outcome; admission yang kembali dormant tetap mengonsumsi
   slot; top-up masuk antrean dan di-re-screen, menolak lagi → dormant lagi). Tidak ada fee ditebak.
2. **`o9` invalid (`FeeRuleError`): dibedakan.** Di fee query transaksi propagate seperti main
   (dicek: `except FeeRuleError: raise`, docstring "abort the proposal / defer the block"). Di query
   khusus pembayaran (wake/arming) diperlakukan sama seperti refusal terkonfirmasi — screening
   dormant, arming = shortfall — karena tidak ada transaksi untuk di-abort dan wake wajib tidak boleh
   meng-abort setiap blok; tetap fail-closed, tidak ada fee ditebak. Leg tidak mem-parse fee sama
   sekali (D07), jadi `FeeRuleError` tidak bisa muncul dari leg.
3. **Leg refusal terkonfirmasi = `o5`-refused.** Non-close menolak seluruh step (reason 5); close
   dialihkan ke origin, tidak di-re-judge — persis jalur `o5` `0`/clause block yang sudah ada, jadi
   `o5` tetap tidak bisa menghentikan close dan provisional tetap tidak pernah leg-policy.
4. **Arming refusal/invalid `o9` = shortfall.** Satu aturan menutup semua kelas lewat jalur shortfall
   yang sudah dipaku: create di release terminal+tercatat (usulan laporan 1 untuk create release
   tercakup, tidak perlu aturan sendiri), spawn/re-arm menolak step induk, credit menolak transfer,
   presented tanpa kunci, wake normal outcome 3, provisional dibuang reason 4.
5. **Fee query transaksi refusal terkonfirmasi: hard-reject transaksi itu** (perilaku main untuk
   exception non-lokal di fee query), tanpa fee/sequence; step yang sudah jalan tetap mengonsumsi
   index/slot (poin 7).
6. **Urutan/short-circuit leg:** index naik, berhenti di refusal pertama non-closing (seperti `break`
   main), semua leg closing dinilai (tiap yang ditolak dialihkan). Tanpa cache lintas-leg maupun
   lintas-step untuk arming (laporan 1; perbaikan laporan 4 yang hanya membatasi dedup ke arming
   ditolak — sesi temporal membuat cache arming se-blok sama tidak sahnya). Satu query per step/release;
   wake memakai ulang `i118` dari screening-nya sendiri, jadi 72/152 tidak berubah. 512 tanpa dedup
   tetap 512 (64x8 memang plafonnya), 512+512 dan recheck 512+512 tidak berubah.
7. **Atomisitas transaksi + jurnal branch:** state pembayaran di loop (holdings, queue, keys,
   outcomes, records, stamps) di-stage di branch transaksi dan hanya commit bila transaksi tetap
   accepted sesudah fee settlement main; hard reject membuangnya bersama journal child (step shared
   transaksi itu ikut dibuang, evaluator dibangun ulang seperti main), sedangkan step sweep/wake yang
   sukses selalu dijurnal. **Index, slot, distinct text, dan nomor urut queue yang sudah terpakai
   TIDAK dikembalikan** (menyimpang dari daftar laporan 1 yang men-stage step indexes): kalau
   dikembalikan, transaksi hard-reject bisa menjalankan step pembayaran tak terbatas di luar cap
   64/10 dan nomor queue terpakai ulang melawan invariant "never reused". Kredit biasa yang ditolak
   meng-hard-reject seluruh `user_tx` multi-transfer, tanpa fee/sequence; approval yang ditolak
   ditandai failed, vote tetap berdiri; retractable tetap di escrow. "Slot and fee consumed" generik
   diubah jadi "slot consumed, fee as above" supaya tidak bertabrakan dengan hard reject tanpa fee.
8. **Budget block-level:** sesi proposal diangkat keluar dari closure transaksi, local request budget
   berlaku juga untuk step sweep/wake; recheck `_step` yang sama, replay termasuk. Ini menamai
   restrukturisasi yang dituntut jalur v2 (juga risiko (c) laporan 4).
9. **Urutan wakes:** loop → due retractables → rule-change releases → wakes → supply check yang
   diperluas → `process_height_transitions`. Beneficiary dan slot flag milik parent; patch yang aktif
   di height ini mengatur blok berikut. **"Parent spec" laporan 1 ditolak**: spec shared bisa berubah
   di loop transaksi (op-0), wake membaca sesi sebagaimana dijurnal, bukan spec parent.
10. **Credit source id** satu istilah di semua tempat (spawn id, step identity, field record, parent
    field): `compute_tx_hash` / approval id / retractable id menurut kelas, semua 32 byte. Kelas
    kredit digabung dengan koreksi kriteria: final transfers saja, retractable bisa defer/lock, tanpa
    kelas klaim #36, refund `retracted` eksplisit tanpa credit step.

11. **Release yang tertahan cap: skip slotless (sweep2 A5).** Yang tidak bisa diambil cap menunda tanpa
    mengonsumsi release slot, yang sesudahnya tetap jalan di dalam cap yang sama. Dicek tidak bertabrakan:
    cap release tetap 8 dan distinct tetap 10 (6 di bawah reservasi); release yang dibangun tetap
    mengonsumsi distinct slot-nya dan yang gagal sebelum build tetap hanya release slot-nya — keduanya
    release yang diproses, bukan yang tertahan, yang tidak dibangun; arming tetap ≤8 kind-12 release
    yang diproses, jadi 72/152 tidak berubah; yang tertahan tetap bisa expire. Maintainer bisa memilih
    strict-stop, yang material adalah teks memakunya.
12. **Spawn di blok yang sama: presented saja yang ditolak (sweep2 A6).** Top-up ke holding yang baru
    di-spawn di blok itu tetap mengkredit reserve. Dicek tidak bertabrakan: top-up reserve-only, tidak
    menjalankan step, tidak meng-arm apa pun, partial terakumulasi, dan penolakan reserve melewati
    16,777,215 tetap berlaku; holding spawn tidak melangkah di blok kelahirannya (wake `0` atau `> i5`,
    bukan dormant), jadi top-up itu tidak membuat entri antrean dan tidak dinilai ulang arming-nya.

13. **Kredit `user_tx` di atas `bv[24]`: hard-reject transaksinya (sweep3 A1).** Dicek sendiri di
    `920e551`: cap amount hanya admission `sendtx`, apply `check_transfer` menerima positif <2^256 dan
    `_execute_fee_era_transfer` men-stage integer penuh; approval/retractable sudah dicap di validator
    bersama, create/top-up/presented dicap desain. Hanya penerima ber-credit-text yang berubah —
    penerima tanpa credit text tetap seperti main — dan kelasnya sama dengan kredit malformed ordinary
    (hard reject seluruh transaksi, staging D11 dibuang, index/slot yang sudah terpakai tetap terpakai).
    Tidak ada truncasi/clamp yang ditebak; tabel record "amounts and reserves `bv[24]`" kini benar.
14. **Probe/build registrasi gagal: release gagal tercatat, bukan apply berhenti (sweep3 A2).** Aturan
    umum payment step (refusal kedua records nothing, apply stops) dikecualikan khusus registrasi:
    build/probe work-exhausted atau wrapper error, atau probe yang tetap ditolak di recheck, menggagalkan
    release-nya tercatat, tanpa teks terpasang/debit, sesuai kalimat release baris 23; overrun/crash
    worker tetap lokal. Distinct slot release yang dibangun tetap terpakai, recheck tetap ≤72 (probe
    di-recheck sekali), evaluator segar ≤10, tanpa outcome/index probe; teks tak terdaftar, jadi release
    lain berhash sama dinilai sendiri.

15. **Identitas akun pembayaran: 48 byte-nya (sweep4 A1).** Dicek sendiri di `920e551`:
    `check_transfer` menerima 96 hex huruf besar/kecil (`_HEX_DIGITS` memuat `A-F`, `lower()` hanya
    cek self-transfer), signature atas `bytes.fromhex`, kredit di-stage ke string mentah
    (`engine.py:2071`); parser rule-change/approval menormalisasi lowercase dan retractable mewajibkan
    lowercase, jadi tanpa aturan ini `to_addr` case-variant bisa melewati credit text (termasuk
    hard-reject >16,777,215) atau mendarat di akun string lain, dan aktor presented case-variant
    ambigu di kunci pays-once. Redaksi usulan diperketat +14: "step credits lowercase hex;
    envelope/debits as main" menggantikan "payment credits land on lowercase hex" — penerima
    `user_tx` tanpa credit text tidak dinormalisasi diam-diam, dan sequence/fee/debit sender mentah
    main tidak tertarik masuk identitas pembayaran (aktor case-variant yang saldonya ada di string
    lain hard-reject di settlement, deterministik). Leg/remainder/reserve step satu string saldo,
    `faucet.spendable` dibaca di string itu; grant ganda case-variant yang sudah mungkin di main
    sendiri tidak diperluas.
16. **Cek >`bv[24]`: di credit staging, tanpa step/slot/distinct, bukan invalidasi budget (sweep4
    A2).** "Final" usulan saja tidak dipakai sebagai pemaku posisi — di baris itu final berlawanan
    dengan parked, bukan dengan belum-lolos-gerbang. Redaksi diperketat +8 jadi "reaching credit
    staging ... consuming no step/slot/distinct text": yang diblok `o5`/saldo atau `FeeRuleError`-nya
    propagate tidak pernah mencapai staging dan vonisnya tetap main; yang mencapai staging di blok
    yang budget-nya penuh hard-reject transaksinya, bukan menginvalidasi blok. "Consuming no"
    (bukan "before any payment step") supaya transfer normal lebih awal dalam `user_tx` multi-transfer
    yang sama tetap mengonsumsi index/slot/distinct-nya sesuai D11. Fee settlement sesudah eksekusi
    tidak mengubah vonis: staging branch dibuang, tanpa fee/sequence.
17. **Bacaan/stamp pemilik: lowercase hex juga (sweep5 A1).** Dicek sendiri di `920e551`: saldo,
    sequence dan `last_transfer_ts` main berkunci string; `_parent_bal` (`engine.py:1500`) membaca
    `faucet.spendable` string itu apa adanya (tanpa record = grant pending, `faucet.py:42-56`),
    `_since_last_transfer` (`engine.py:1559`) membaca `parent_lts.get(addr, 0)` (tanpa record =
    sentinel never-sent), stamp main ke string (`engine.py:3288`); hanya `clause_for`
    (`rule_offers.py:488`) yang me-lowercase sendiri, jadi clause yang benar ditemukan tetapi inputnya
    tidak dipaku poin 15. Lubangnya khusus step kredit `user_tx` (pemilik = `to_addr` mentah campuran,
    `tx_checks.py:21-27`, di-stage apa adanya `engine.py:2071`; pemilik holding dari `S2` 48 byte):
    bacaan mentah memberi `i2` grant pending + `i16` never-sent, clause cooldown pemilik lolos hanya
    dengan casing, stamp mendarat di string huruf-besar, dan query arming spawn kredit bisa menghargai
    `o9` dari string mentah. "owner reads and stamp" menutup `i2`/`i16` leg, query arming/wake pemilik
    (spawn kredit: credited account = pemiliknya) dan stamp sekaligus, tanpa menyentuh bacaan envelope
    pengirim (fee/sequence/debit presenter, top-up, payer tetap string mentah main, poin 15);
    holding/approval/retractable/create sudah lowercase, beneficiary fee wake lowercase atau proposer
    (`governance.py:144-166`). Angka/cap tidak berubah, record tidak bertabrakan.

18. **Kredit fee wake: lowercase hex juga (sweep6 A1).** Dicek sendiri di `920e551`: poin 17 benar
    beneficiary governance lowercase atau proposer, tetapi casing proposer-nya tidak dipaku —
    `validate_fee_beneficiary` (`governance.py:144-166`) mewajibkan pubkey governance lowercase,
    sedangkan default main `fee_beneficiary or proposer_pubkey` dikredit apa adanya
    (`engine.py:3189-3197`) dari `block.header.proposer_pubkey` mentah (`engine.py:903`); canonical
    bytes dan tanda tangan atas byte (`block.py:90`, `engine.py:790`), cek validator set/stake
    me-lowercase dulu (`engine.py:652,710`), `canonicalize_proposer_yid` (`serialization.py:72-88`)
    hanya umpan Tau. Jadi header proposer huruf besar/campuran sah, dan kredit step lowercase +
    "envelope/debits as main" + "the ordinary fee beneficiary" membuka dua bacaan fee wake (kredit
    step lowercase vs string header mentah); string mentah tanpa record membaca `faucet.spendable`
    grant pending (`faucet.py:42-56`), jadi `accounts_hash`/supply yang dimaterialisasi bisa beda
    antar bacaan. "step/wake-fee credits" memaku hanya kredit `i118` wake — normal, paket ditolak
    yang reserve-nya tetap didebit, dan close provisional yang sah (`i118` didefinisikan wake fee)
    — ke lowercase hex; fee transaksi presented/top-up/create/`user_tx` tetap envelope main
    termasuk string header mentah, beneficiary governance sudah lowercase, debit
    reserve/shortfall/angka/cap tidak berubah, record tidak bertabrakan.

## Tabel temuan (a): diterima / ditolak-diturunkan

| Laporan | Temuan | Vonis | Edit |
|---|---|---|---|
| 1 A1 | dedup leg + arming + tabel record | diterima (alasan clause-berubah tidak ditulis; aturan tanpa-cache menutupnya) | D12, D18, R05 |
| 1 A2 | StepRefused/FeeRuleError/urutan leg/budget block-level, `o5` tak terparse | diterima; "stops apply" wake ditolak → dormant; create-release tercakup arming=shortfall | D01, D07, D12 |
| 1 A3 | atomisitas branch, seluruh user_tx | diterima; step index tidak di-stage (cap/never-reused) | D10, D11 |
| 1 A4 | credit source id, kelas, refund retract | diterima, digabung 2-A7 | D03, D08, D21, D22, D30 |
| 1 A5 | faucet spendable | diterima, dipadatkan | D19 |
| 1 A6 | urutan wakes vs transitions | diterima kecuali "parent spec" (spec berubah di loop) | D02 |
| 1 sisa | "credit legs pass the owner's o5" | diterima (murah) | D38 |
| 2 A1 | pays-once bukan per period, second execution | diterima | D24 |
| 2 A2 | tanpa update, holding baru tidak menggantikan | diterima | D25 |
| 2 A3 | partial/false completion bukan jaminan node | diterima | D26 |
| 2 A4 | no-change event id bisa dipakai ulang | diterima | D27 |
| 2 A5 | close redirect, i16 bersyarat-beku, tanpa #31 | diterima; "get both maps once" diubah "judged in order" (short-circuit) | D28 |
| 2 A6 | tanpa closed status/total/schedule | diterima, klaim reads positif dipertahankan | D29 |
| 2 A7 | retractable defer/lock, tanpa #36 | diterima, digabung 1-A4 | D30 |
| 2 A8 | tanpa owner/credit removal, escape | diterima | D31 |
| 2 A9 | delay tanpa outcome/record | diterima | D14 |
| 2 A10 | dokumentasi di gate | diterima | D34 |
| 3 A1 | binding efektif -Os | diterima | R01 |
| 3 A2 | monthly/grant branch + equality provisional | diterima, dipadatkan; record disinkronkan | D32, R04 |
| 3 A3 | drain/rate first-attempt | diterima kedua teks | D23, R06 |
| 3 A4 | index storage bukan bound | diterima (22.01 GB; orphans/overhead sudah di teks record-design lain) | D20 |
| 3 A5 | path modul, sibling override, flag Python | diterima, dipadatkan | R08 |
| 3 A6 | timeout/exit/pass line | diterima, dipadatkan | R09 |
| 4 A1 | refusal wake/fee/arming/close | diterima, kebijakan dormant-nya yang dipakai, diperluas FeeRuleError | D01 |
| 4 A2 | credit source | diterima (= 1-A4) | D03, D08, D21, D22 |
| 4 A3 | dedup leg, short-circuit, jurnal | leg/jurnal diterima; fix arming-nya ditolak, diganti tanpa-cache lintas-step | D12, D18 |
| 4 A4 | kredit multi-transfer, fee/sequence, vote | diterima + staging laporan 1 | D10, D11, D16 |
| 4 A5 | faucet akun baru | diterima (= 1-A5) | D19 |
| 5 A1 | leading-zero/ASCII stream | diterima | D04 |
| 5 A2 | shape rule di malformed | diterima | D17 |
| 5 A3 | deviasi driver belum diakui | diterima | R02, R03 |
| 5 A4 | `!` berulang, primary/literal berkurung | diterima, dipadatkan | D05, D06 |
| 5 A5 | teks tanpa input gagal wrapper | diterima record + design (opsionalnya ikut, dipadatkan) | R07, D33 |
| 5 A6 | tiga absolut/istilah | diterima ketiganya | D09, D13, D15 |
| sweep-design A1 | proposal dirty: sweep/wake di evaluator transaksi ditolak, branch/sesi basi | diterima; sesi current, dirty direkonstruksi dulu, sweep/wake tanpa branch | D01 |
| sweep-design A2 | fee di kelas envelope "runs no step" vs settlement sesudah eksekusi/staging | diterima, urutan main; dua kalimat lama yang ikut bertabrakan diselaraskan (refused-before-running dan refused presentation hanya bila accepted) | D39, D40, D42 |
| sweep-evidence A1 | konstanta ASCII/leading-zero, primary, kurung term lebar | diterima | D04, D06 |
| sweep-evidence A2 | recheck 64 melupakan 8 registration probe | diterima: 72 kedua teks | D41, R10 |
| sweep2 A1 | screening cohort unstepped selain fee-short: slot distinct/step + `F` | diterima kedua teks; refusal/invalid `o9`/unrepresentable memang mengonsumsi slot screening 80 tanpa step | D43, D23, R11 |
| sweep2 A2 | top-up ditolak sebelum jalan vs hard reject fee-plus-top-up | diterima: hanya top-up yang diterapkan masuk settlement | D40 |
| sweep2 A3 | staging loop tanpa saldo akun; outcome "last step that ran" vs hard reject | diterima keduanya | D11, D44 |
| sweep2 A4 | step identity kredit bertabrakan pada `user_tx` multi-transfer | diterima: source id+step index | D08 |
| sweep2 A5 | release tertahan cap: slot + entri sesudahnya | diterima, kebijakan skip slotless (poin 11) | D02 |
| sweep2 A6 | "one naming a holding spawned earlier that block" ambigu | diterima, presented saja (poin 12) | D39 |
| sweep3 A1 | kredit `user_tx` >16,777,215: cap hanya admission, apply <2^256, `i106` tak bisa membawanya | diterima, dicek ulang `920e551`; hard-reject transaksi (poin 13) | D45 |
| sweep3 A2 | probe registrasi ditolak/error/work-exhausted: release gagal vs apply berhenti | diterima; redaksi diperketat +1 agar build gagal tetap bervonis dan refusal yang lolos recheck tidak menggagalkan (poin 14) | D46 |
| sweep4 A1 | penerima/aktor `user_tx` case-variant melewati credit text; string saldo terbuka | diterima, dicek ulang `920e551`; redaksi diperketat +14 (step credits saja, envelope/debits main; poin 15) | D47 |
| sweep4 A2 | kredit >`bv[24]` belum final / di blok penuh: hard-reject vs blok invalid vs slot terpakai | diterima, dicek ulang gerbang `920e551`; posisi dipaku di credit staging, +8 (poin 16) | D45 |
| sweep5 A1 | kredit `user_tx` case-variant: `i2`/`i16` pemilik, stamp, arming spawn bisa membaca string mentah (grant pending + never-sent, bypass cooldown) | diterima, dicek ulang `920e551`; usulan persis +23 (poin 17) | D47 |
| sweep6 A1 | fee wake ke proposer case-variant: kredit step lowercase vs beneficiary string header mentah (grant pending, `accounts_hash` beda) | diterima, dicek ulang `920e551`; usulan persis +9, tanpa pangkasan (poin 18) | D47 |
| (c) terpilih | starvation retractable (4), raw text cap (1), missing mentioned output (5) | diterima karena murah dan sekarang diketahui | D35, D37, D36 |
| (c) lain | wire fields 12/13, kopling temporal sebagai risiko, fee tak terwakili mungkin mustahil, boundary satu sisi, ergonomi dll. | tidak diedit: risiko penilaian, bukan kesalahan teks; kopling temporal kini terlihat dari D01/D12 sendiri | — |

Tidak ada (a) yang ditolak seluruhnya, termasuk keempat (a) sweep v3, keenam (a) sweep2 design, kedua (a) sweep3,
kedua (a) sweep4, satu (a) sweep5, dan satu (a) sweep6
(masing-masing dicek ulang ke teks v3: substring yang dikutip persis ada tepat 1x, dan
kontradiksi/ambiguitasnya nyata); yang ditolak adalah komponen kebijakan/redaksi di atas. Usulan
sweep2 dipakai persis (+35 design, record delta 0), tanpa pangkasan baru. Sweep3 dipakai dengan satu
pengetatan redaksi A2 (+1, poin 14) dan kelima pangkasannya persis (-233). Sweep4 dipakai dengan
pengetatan redaksi A1 +14 / A2 +8 (poin 15/16) dan kelima pangkasannya persis (-236). Sweep5 dipakai
persis (+23, poin 17) dan pangkasannya persis (-48). Sweep6 dipakai persis (+9, poin 18),
tanpa pangkasan.

## Pangkasan (hanya pengulangan/narasi; klaimnya hidup di tempat lain)

Design: T-D1 "stated v1 behaviour" (label; entrinya kini digabung di D44); T-D2 slogan install fee (wake debit dipaku di fees; digabung D42);
T-D3 "chain ends in one transaction" (single-hop di kalimat sebelumnya; digabung D45); T-D4 "No wake cursor"
(duplikat "No scan cursor"); T-D5 "load-bearing" (narasi; digabung D46); T-D6 "implementation waits for approval"
(gate after approval + PR held); T-D7 "I claim no credit" (main yang mengubah, dinyatakan);
T-D8 immutable/policy-change (immutable di kalimat pertama model + D25); T-D9 out-of-range hard
reject (envelope di bawahnya); T-D10 absent defaults lama (totalisasi di fragment); T-D11 T tanpa
period-start register (composition: stores only drawn); T-D12 allowance/window/refund T (composition
sendiri); T-D13 inclusion≠completeness (rasional); T-D14 retained settled (pruned tidak terbukti,
kalimat sebelumnya); T-D15 queue tidak drain di atas rate (aritmetika record; digabung D23); T-D16 post-hoc
(rasional; aborted inside the call dipaku; digabung D46); T-D17 "Schedule is rule state" (judul); T-D18 "it decides
nothing"; T-D19 "amounts alone never the packet"; T-D20 dormant tanpa blok (syarat flag clear);
T-D21 empty block root (empty root didefinisikan, field wajib); T-D23 owner/origin di preimage
(preimage menunjukkannya, origin=owner di bawah); T-D24 contoh Alice/Bob; T-D25 never-closing
(D25: hanya text close); T-D26 128 s (konversi 64x2 s); T-D27 eviction replayable (rasional; digabung D08);
T-D28 "nobody signs a wake" (wake wajib konsensus).
Record: T-R1 recheck membayar build lagi (angka wall menunjukkannya); T-R2 "that is why totalizes"
(narasi); T-R3 "constants do not serve that scale" ("outside the target").
Tidak ada gap yang diakui dibuang, tidak ada klaim diperkuat; honestly-open hanya berubah di D33
(diketahui gagal, bukan "whether") dan D34 (dokumentasi masuk gate).
Sweep v3 tidak butuh pangkasan narasi baru di luar substring yang diedit: usulan laporan +177 ditulis
ulang hemat jadi +58 dengan pemadatan redaksi di dalam editnya sendiri — "transaction closure" →
"closure" (D01); daftar envelope dan "fee/sequence" dengan garis miring, "increments sequence and
pays its fee", "cannot replay" tanpa "under the same sequence" (kenaikan sequence-nya tetap tertulis)
(D39/D40); "envelope-passing" → "accepted" (D42); satu klausa "all ASCII, leading zeros only in `v`"
menggantikan klausa stream + konstanta terpisah (D04, -10 terhadap v3 sebelum sweep); "casts of
primary terms", "input/constant only", "`=`/`!=` only" (D06). Tidak ada aturan, klaim, gap, atau
angka yang dibuang; satu-satunya angka berubah adalah koreksi 64 → 72 recheck steps.

Sweep3 -233, semuanya narasi/label dan klaimnya hidup: (1) "worse than the about-28 s text" -66
(perbandingan retoris; 100.774/27.766/18.587/4.616 s tetap di design, tabel di record); (2) "for the
reason in the fragment below" -38 (alasannya langsung sesudah titik dua); (3) kurung "far shorter
texts…no screen is a time bound" -92 (record memuat argumen operator-cap persis, design mempertahankan
"no operator cap from samples" + "Static caps and the fragment do not bound engine time"); (4) "a stated
v1 choice" -20 (aturan satu fee kredit penuh tetap); (5) "a stated limit" -17 (single-hop penuh tetap,
diulang di acceptance). Tidak ada aturan, angka, gap, atau klaim dibuang; honestly-open tidak berubah.

Sweep4 -236, semuanya narasi/label dan klaimnya hidup: (1) rasional aktor di kunci presented -94
(kunci `(holding id, actor, event id)` tertulis, acceptance "keys bind actor+event"; digabung D08);
(2) "a stated v1 limit on spawn chains" -36 (spawn target pra-registrasi penuh + honestly-open
"spawn targets pre-registered"; T-D29); (3) "no capacity from a warm cache" -31 ("cache hit or not"
se-kalimat + "regardless of cache" di budget; digabung D12); (4) "The risk is liveness, not a split:"
→ "A text" -35 (apply berhenti + probe tidak membuktikan semua vektor tetap penuh; digabung D01);
(5) "since the 8,192-byte cap applies to it" -40 (cap totalized 8.192 byte dipaku di registration;
digabung D06). Tidak ada aturan, angka, gap yang diakui, atau klaim dibuang; honestly-open tidak berubah.

Sweep5 -48, satu rasional dan klaimnya hidup: "; literal recipients make all-distinct realistic"
(penerima literal dipaku di Recipients, "Addresses the rule writes — a literal, …", dan seluruh angka
all-distinct tetap di design dan record; digabung D23). Tidak ada aturan, angka, gap yang diakui, atau
klaim dibuang; honestly-open tidak berubah.

## Cek silang v3

- Angka tidak berubah selain recheck payment 64 → 72 steps (64 step + 8 probe; evaluator tetap
  ≤10 per distinct text): 512 leg tanpa dedup = 512 shared + 512 clause, 1.024 leg evaluations,
  recheck 512+512, 80 screening, arming ≤72, 152, 64/10/48/6/16/4/12/3, 640 record. Short-circuit
  hanya menurunkan evaluasi aktual, bukan plafon. D23/R06 mengkualifikasi, bukan mengubah, angka drain.
- Sweep v3 dicek silang: dirty direkonstruksi sebelum sweep/wake dan tanpa branch hanya untuk
  sweep/wake (jurnal branch transaksi di D12 tetap); fee settlement sesudah eksekusi cocok staging
  D11 (index/slot/distinct/nomor antrean tetap terpakai pada hard reject fee) dan D39/D42 membatasi
  fee/sequence terbayar pada transaksi accepted; grammar D04 menutup `N`/`W` stream dan konstanta
  sekaligus ("leading zeros only in `v`", semua ASCII).
- Istilah: `credit transaction`/`credit-transaction`/`crediting transaction`/`distinct leg`/
  `identical leg`/`identical maps`/`512 distinct`/`always terminates`/`64 holding steps` = 0 di kedua
  v3; "credit source id" 2x + "credit-source" 1x di design (step identity kini "source id+step index").
- Kontradiksi antar edit dicek: refusal screening dormant vs admission slot (slot tetap terpakai,
  teks v2), provisional tidak pernah leg-policy (close redirect), arming shortfall vs reason 4,
  hard reject tanpa fee vs D16 "fee as above", staging vs index terpakai, jurnal branch vs replay,
  supply check sesudah wakes vs D19 spendable, D28 "in order" vs D12 short-circuit, D32 equality vs
  R04, D14 delay tanpa outcome vs outcome refusal (attempt, bukan delay).
- Sweep2 dicek silang: `unstepped` menutup fee-short/refusal terkonfirmasi/invalid `o9`/unrepresentable
  di scan cohort dan `F` kedua teks (sebutan fee-short lain adalah kasus/contoh dan tetap benar;
  admission deferred tetap mengonsumsi slot dan distinct claim-nya, teks v2); `fee/applied-top-up`
  cocok settlement sesudah eksekusi dan daftar refused-before-running; `balances` di staging menutup
  kredit leg/remainder/reserve close/debit top-up pada hard reject, index/slot/distinct/nomor antrean
  tetap terpakai, dan outcome kini step terakhir yang commit; step index membedakan credit step dalam
  satu `user_tx` multi-transfer (spawn id/record sudah membawanya); A5/A6 di poin 11/12. Tidak ada
  angka berubah: 80/76 screening, lantai 12/3, 8 release, 72/152, 64/10 tetap. Sisa lama
  `fee-plus-top-up`/`last step that ran`/`request-id order`/`and one naming`/`fee-short leaves`/
  `` `F` fee-short `` = 0 di kedua v3.
- Sweep3 dicek silang: A1 hanya `user_tx` ber-credit-text (approval/retractable dicap main,
  create/top-up/presented dicap desain, penerima tanpa credit text seperti main), hard reject cocok
  staging D11 dan tanpa fee/sequence kredit ordinary; A2 cocok release baris 23 (tercatat, no debit,
  never a block invalidation), distinct slot terbangun tetap terpakai, 72 recheck/10 evaluator/8 probe
  tidak berubah, overrun/crash lokal seperti kalimat worker. Record tidak disentuh: tidak ada kalimat
  yang bertabrakan, "amounts and reserves `bv[24]`" justru menjadi benar. Sisa lama
  `a text not shown under it`/`about-28 s`/`stated v1 choice` = 0 di design v3.
- Sweep4 dicek silang: identitas 48 byte hanya matching pembayaran (credit mapping, aktor
  kredit/presented, penerima leg) + kredit step lowercase; create/approval/retractable sudah
  lowercase di main, penerima tanpa credit text dan envelope/sequence/fee/debit sender seperti main,
  `S2`/`S4`/record 48 byte konsisten, cap 1.024 kunci kini per aktor byte. Cek >`bv[24]` di staging
  cocok urutan main (shared `_step`/`FeeRuleError` → `o5` → saldo → staging), tanpa step/slot/distinct
  cocok "screening alone and pre-step refusals consume none", tidak bisa menghabiskan cap 64/10 dan
  bukan pengecualian budget kedua untuk step yang jalan (retractable deferral tetap satu-satunya);
  index/slot transfer lebih awal dalam transaksi yang sama tetap terpakai (D11). Angka tidak berubah.
  Record tidak disentuh: "amounts and reserves `bv[24]`" dan gate "credit fail-closed behaviour"
  tetap benar dan tidak mengklaim kasus casing/budget ini. Sisa lama `squat another`/
  `limit on spawn chains`/`warm cache`/`risk is liveness`/`cap applies to it` = 0 di design v3.
- Sweep5 dicek silang: "step credits, owner reads and stamp lowercase hex; envelope/debits as main"
  hanya string pemilik pembayaran — `i2`/`i16` leg (shared + clause, clause-nya sendiri sudah
  ternormalisasi di main), query arming (create/spawn/re-arm, credited account = pemilik spawn kredit)
  dan wake, stamp last-transfer; envelope/sequence/fee/debit presenter/payer/top-up dan penerima tanpa
  credit text tetap seperti main, `faucet.spendable` kredit step di string lowercase yang sama,
  grant ganda case-variant main sendiri tidak diperluas. Angka/cap tidak berubah. Record tidak
  disentuh: tidak ada kalimat casing/bacaan pemilik yang bertabrakan dan gate-nya tidak mengklaim kasus
  ini. Sisa lama `step credits lowercase`/`literal recipients make` = 0 di design v3.
- Sweep6 dicek silang: redaksi final D47 "step/wake-fee credits, owner reads and stamp lowercase
  hex; envelope/debits as main" — hanya kredit fee wake `i118` yang baru dipaku lowercase
  (normal/ditolak/close provisional; `i118` wake fee, `0` selain cause `2`), fee transaksi
  (presented/top-up/create/`user_tx`) tetap envelope main termasuk ke string header proposer
  mentah, beneficiary governance sudah lowercase sehingga hanya default proposer yang berubah
  dari ambigu jadi dipaku; debit reserve, shortfall close, `faucet.spendable` di string lowercase,
  angka/cap tidak berubah, tanpa pangkasan. Record tidak disentuh: tidak ada kalimat
  beneficiary/casing yang bertabrakan dan gate-nya tidak mengklaim kasus ini. Sisa lama
  `step credits, owner` = 0 di design v3; `step/wake-fee credits` = 1x.
- Driver tertanam record byte-identik v2 (17.763 dan 16.833 karakter blok), tidak disentuh.
- Sisa yang disadari: field wire 12/13 belum dibekukan namanya, meter/cap tetap gap terbesar;
  kebijakan dormant untuk `o9` invalid khusus pembayaran adalah deviasi sadar dari strict main,
  dinyatakan di teks ("as main" hanya untuk transaksi), maintainer bisa menolaknya.

## Edit design (aturan/koreksi)

### D01-refusal-policy+session+T-sweep3-2+T-sweep4-4 — baris v2 7 — lama unik 1x, delta +333

Lama:
> Fee queries and the shared-spec half of a leg `o5` check keep that recheck, replay included; the owner's clause, in the policy worker, keeps its own fresh-process fallback and deterministic refusal as a block. A payment step is different, for the reason in the fragment below: a v1 text has exactly one semantic packet for every input vector, so an engine refusal of one is an engine failure or internal timeout, never a verdict. It is rechecked on a fresh full-width payment evaluator — at most one per distinct text a block, reused for that text's recheck steps that block, no journal replay; the isolated worker is not main's proposal session, so `_step` does not cover it — a packet from the recheck is the packet, a second refusal or error records nothing — no outcome, debit, backoff, wake, register or pays-once change — and apply stops or defers under main's local-error semantics. The risk is liveness, not a split: a text

Baru:
> Fee/leg shared steps keep that recheck, replay included, via the current proposal session lifted from the closure, local request budget on sweep/wake too (dirty: reconstruct first, no branch); the owner's clause keeps its fresh-process fallback, deterministic refusal a block. Confirmed shared refusal: leg = `o5`-refused (close redirected); transaction fee query hard-rejects the transaction; arming = shortfall; wake screening dormant, as unrepresentable, no debit/outcome. Invalid `o9` (`FeeRuleError`) propagates for a transaction, as main; payment-only, it likewise sends screening dormant, arming = shortfall. A payment step is different: a v1 text has exactly one semantic packet for every input vector, so an engine refusal of one is an engine failure or internal timeout, never a verdict. It is rechecked on a fresh full-width payment evaluator — at most one per distinct text a block, reused for that text's recheck steps that block, no journal replay; the isolated worker is not main's proposal session, so `_step` does not cover it — a packet from the recheck is the packet, a second refusal or error records nothing — no outcome, debit, backoff, wake, register or pays-once change — and apply stops or defers under main's local-error semantics. A text

### D02-ordering+release-skip — baris v2 23 — lama unik 1x, delta +197

Lama:
> defers in request-id order, never terminally failing for budget alone, though it can expire while deferred. A release that builds a text consumes its distinct slot even if a later check fails it; one failed before any build consumes only its release slot; a present text already registered is hash-checked only, not re-screened or rebuilt. The full screen, build included, runs only at release; park, admission and preview check fields and structure only and build nothing. Ordering adopts main's: transaction loop, release sweep, wakes.

Baru:
> defers slotless in id order, later ones still run, never terminally failing for budget alone, though it can expire while deferred. A release that builds a text consumes its distinct slot even if a later check fails it; one failed before any build consumes only its release slot; a present text already registered is hash-checked only, not re-screened or rebuilt. The full screen, build included, runs only at release; park, admission and preview check fields and structure only and build nothing. Ordering adopts main's, wakes before height transitions: loop, due retractables, rule-change releases, wakes, extended supply check, `process_height_transitions` — parent beneficiary/slot flag; a patch activating here governs next block.

### D03-credit-source-def — baris v2 39, lama unik 1x, delta +34

Lama:
> or credit transaction id for a credit-step spawn

Baru:
> or credit source id (`compute_tx_hash`/approval/retractable id) for a credit spawn

### D04-leading-zero+constant — baris v2 45, lama unik 1x, delta +27

Lama:
> streams exactly `i<N>[t]:bv[W]`/`o<N>[t]:bv[W]`, a constant `{ v }:bv[W]` with `v` decimal, `#x` or `#b`,

Baru:
> streams exactly `i<N>[t]:bv[W]`/`o<N>[t]:bv[W]`, a constant `{ v }:bv[W]`, all ASCII, leading zeros only in `v` (decimal/`#x`/`#b`),

### D05-grammar-not — baris v2 45, lama unik 1x, delta +9

Lama:
> then `!`, parentheses and atoms

Baru:
> then repeated `!`, parentheses and atoms

### D06-grammar-primary+T-sweep4-5 — baris v2 45 — lama unik 1x, delta +12

Lama:
> `*` with a literal on one side, `/`/`%` only by a non-zero literal — and the zero-extending `(bv[64])` cast of a primary `bv[24]` term; `bv[256]`/`bv[384]` terms are only an input or constant, compared only by `=`/`!=`. No quantifiers, temporal operators, references, definitions, shifts, intervals, or outputs in a condition or right-hand side. The node parses this itself from the canonical bytes, refusing anything outside it, then totalizes for the mentioned outputs: a conditional totalizes both branches for the same set, a disjoint conjunction sends each output to the operand mentioning it (one mentioned by neither, to the left), and an assignment fills what remains with the defaults above; unmentioned outputs are defaulted by the node. Serialization is frozen exactly as run in the record driver, since the 8,192-byte cap applies to it

Baru:
> `*` with a literal on one side, `/`/`%` only by a non-zero literal — and zero-extending `(bv[64])` casts of primary `bv[24]` terms (parenthesized term = primary; literals may be parenthesized); `bv[256]`/`bv[384]`: input/constant only, parentheses allowed, `=`/`!=` only. No quantifiers, temporal operators, references, definitions, shifts, intervals, or outputs in a condition or right-hand side. The node parses this itself from the canonical bytes, refusing anything outside it, then totalizes for the mentioned outputs: a conditional totalizes both branches for the same set, a disjoint conjunction sends each output to the operand mentioning it (one mentioned by neither, to the left), and an assignment fills what remains with the defaults above; unmentioned outputs are defaulted by the node. Serialization is frozen exactly as run in the record driver

### D07-o5-unparseable — baris v2 47, lama unik 1x, delta +10

Lama:
> reading `o5` only (absent allows, `0` blocks, no fee charged from that step)

Baru:
> reading `o5` only (absent allows, `0` or unparseable blocks, no fee parsed or charged)

### D08-step-identity+T-D27+T-sweep4-1 — baris v2 47 — lama unik 1x, delta -136

Lama:
> The actor is in the presented key so one sender cannot squat another's event id with a no-op. A presented packet changing nothing (no leg, spawn, register, wake or close change; the outcome update alone is not a change) records no key. Stored presented keys are capped at 1,024 per holding, beyond which presented steps are refused; only a wake can then close it. With no owner-unilateral close, a never-closing holding at the cap refuses presented steps for life (wakes unaffected; with no wake, only a design change reopens it); eviction would make a key replayable. Step identity is that key, the wake value, and for a credit step the crediting transaction id

Baru:
> A presented packet changing nothing (no leg, spawn, register, wake or close change; the outcome update alone is not a change) records no key. Stored presented keys are capped at 1,024 per holding, beyond which presented steps are refused; only a wake can then close it. With no owner-unilateral close, a never-closing holding at the cap refuses presented steps for life (wakes unaffected; with no wake, only a design change reopens it). Step identity is that key, the wake value, and for a credit step the source id+step index

### D09-close-terminates — baris v2 49, lama unik 1x, delta -1

Lama:
> so a close always terminates

Baru:
> so `o5` cannot stop a close

### D10-credit-hard-reject — baris v2 49, lama unik 1x, delta +15

Lama:
> refuses the transfer fail-closed, rather than letting the credit land unsplit or held without an end — a parked approval so refused is marked failed, no debit, as main marks it;

Baru:
> refuses the transfer fail-closed — an ordinary one hard-rejecting its whole transaction, no fee or sequence; a parked approval so refused is marked failed, no debit, vote standing, as on main;

### D11-staging — baris v2 49 — lama unik 1x, delta +251

Lama:
> a valid packet's unlegged remainder stays with the owner.

Baru:
> a valid packet's unlegged remainder stays with the owner. Loop payment state (holdings, queue, keys, outcomes, records, stamps, balances) stages in the transaction branch, committing only if accepted after fee settlement; hard reject discards it, indices/slots/distinct/queue sequence numbers still consumed.

### D12-leg-dedup-journal+T-sweep4-3 — baris v2 57 — lama unik 1x, delta +104

Lama:
> , no capacity from a warm cache. The API exposes no built-representation size; record RSS/`tref_count` observations are not one, and cache memory stays open. Leg `o5`: identical leg maps evaluated once, at most 512 distinct (64 x 8), so at most 512 shared `_step`s plus 512 clause evaluations, in the work budget; shared steps are journaled in apply order, wakes included, so replay reproduces the session.

Baru:
> . The API exposes no built-representation size; record RSS/`tref_count` observations are not one, and cache memory stays open. Leg `o5`: legs in index order, no cross-leg cache (temporal session), stopping at a non-closing refusal, closing legs all judged; at most 512 (64 x 8) shared `_step`s + 512 clause evaluations, in the work budget; successful payment shared steps (fee/arming/leg) journal in apply order — transaction branch (discarded on hard reject), sweep/wake kept — replay reproducing the session.

### D13-wake-attempt — baris v2 63, lama unik 1x, delta -3

Lama:
> each holding is attempted at most once a block

Baru:
> each wake is attempted at most once a block

### D14-missed-outcome — baris v2 63, lama unik 1x, delta +10

Lama:
> whether it still pays, skips or catches up is the text's decision from `i5`, and the payee has the outcome and any record.

Baru:
> whether it still pays, skips or catches up is the text's decision from `i5`; delay writes no outcome, only applied movements record.

### D15-64-payment — baris v2 77, lama unik 1x, delta +0

Lama:
> Per block at most 64 holding steps

Baru:
> Per block at most 64 payment steps

### D16-malformed-fee — baris v2 79, lama unik 1x, delta +0

Lama:
> A malformed packet is refused atomically, slot and fee consumed (a wake fee from the reserve alone; a refused packet never closes and never takes the balance shortfall), the wake deferring under backoff. The provisional stream is the one fee exception:

Baru:
> A malformed packet is refused atomically, slot consumed, fee as above (a wake fee from the reserve alone; a refused packet never closes or takes the balance shortfall), the wake deferring under backoff. The provisional stream is the wake fee exception:

### D17-malformed-shape — baris v2 85, lama unik 1x, delta +22

Lama:
> malformed packet (unregistered spawn hash,

Baru:
> malformed packet (any shape rule above, unregistered spawn hash,

### D18-arming-cache — baris v2 85, lama unik 1x, delta +0

Lama:
> identical maps are evaluated once in apply order (a wake re-arm and spawn reuse `i118`)

Baru:
> no cross-step cache (one query a step or release; a wake re-arm and spawn reuse `i118`)

### D19-faucet — baris v2 93, lama unik 1x, delta +37

Lama:
> so payment movements mint or burn none; the faucet grant is the only mint.

Baru:
> every account debit or credit reads `faucet.spendable`, so movements mint or burn none beyond the faucet grant.

### D20-storage — baris v2 97, lama unik 1x, delta +28

Lama:
> Storage: records and index at most about 22.0 GB + 3.5 GB over retention;

Baru:
> Storage: records at most 22.01 GB over retention + ~3.5 GB index at assumed 64 B/entry (not a bound);

### D21-record-source-field — baris v2 103, lama unik 1x, delta -5

Lama:
> parent-holding-or-credit-transaction id 32

Baru:
> parent-holding-or-credit-source id 32

### D22-parent-field — baris v2 103, lama unik 1x, delta -2

Lama:
> parent field: credit transaction on cause `0`

Baru:
> parent field: credit source id on cause `0`

### D23-drain-qualifier+F-unstepped+T-D15+T-sweep5 — baris v2 111 — lama unik 1x, delta -62

Lama:
> (holdings, not accounts; literal recipients make all-distinct realistic), inside an envelope of 100,000 live holdings, 10,000 texts, 800,000 keys, 100,000 deferred entries and 100,000 credit mappings. Floors are slot and screening floors, conditional on the work budget, not a wall-clock guarantee while cap and meter are open. At 30 s, deferred saturated, 10,000 due drain in 834 blocks (6.95 hours) shared-text and 3,334 (27.8 hours) all-distinct; deferred empty, 625 and 2,500; no flood, 167/1,112 saturated and 157/1,000 without. Delay includes screening as a sum: with `N` payable attempts ahead (expiring backoff and refusals counted) and `F` fee-short entries screened first, a target steps within `⌈(N+1)/12⌉ + ⌈F/76⌉` blocks shared and `⌈(N+1)/3⌉ + ⌈F/76⌉` all-distinct under a flood with deferred saturated, provided the window holds enough payable entries of the selected texts. Number due alone does not establish delay; no mixed-text run is claimed. Sustained rates, 100,000 and 1,000,000 due (8,334/33,334 and 83,334/333,334 blocks, outside the target), idle conversions and O(state) hash arithmetic (about 191.32 MB a computation at the envelope) are in the record. Above the stated rates the queue does not drain.

Baru:
> (holdings, not accounts), inside an envelope of 100,000 live holdings, 10,000 texts, 800,000 keys, 100,000 deferred entries and 100,000 credit mappings. Floors/drain/rate figures are slot/screening only, conditional on work budget and first-attempt applies (refusals back off), not wall-clock while cap/meter open. At 30 s, deferred saturated, 10,000 due drain in 834 blocks (6.95 hours) shared-text and 3,334 (27.8 hours) all-distinct; deferred empty, 625 and 2,500; no flood, 167/1,112 saturated and 157/1,000 without. Delay includes screening as a sum: with `N` payable attempts ahead (expiring backoff and refusals counted) and `F` unstepped entries screened first, a target steps within `⌈(N+1)/12⌉ + ⌈F/76⌉` blocks shared and `⌈(N+1)/3⌉ + ⌈F/76⌉` all-distinct under a flood with deferred saturated, provided the window holds enough payable entries of the selected texts. Number due alone does not establish delay; no mixed-text run is claimed. Sustained rates, 100,000 and 1,000,000 due (8,334/33,334 and 83,334/333,334 blocks, outside the target), idle conversions and O(state) hash arithmetic (about 191.32 MB a computation at the envelope) are in the record.

### D24-pays-once — baris v2 115, lama unik 1x, delta -23

Lama:
> presented pays-once is keyed, wake once-only is the implicit `o125` rule above, before/after presentations possibly applied no-ops, not rejections, the text's window deciding;

Baru:
> keys bind actor+event and `o125` one wake value, not a period: second/before/after packets are the text's, possibly applied no-ops, not node rejections;

### D25-cancel-update — baris v2 115, lama unik 1x, delta -14

Lama:
> there is no owner cancel in v1, so "cancel prevents all" is met only by a text-written close — a stated deviation;

Baru:
> no owner cancel/update: a new holding does not supersede the old; only a text-written close ends it;

### D26-partial — baris v2 115, lama unik 1x, delta +11

Lama:
> short funds refuse or go dormant without debt, partial payment or false completion;

Baru:
> short funds: the node bars debt/over-balance only; partial/false completion is text behaviour;

### D27-replay — baris v2 115, lama unik 1x, delta -5

Lama:
> replay fails by sequence, pays-once and signed envelope, cross-network replay is not shown or extended here;

Baru:
> signed replay fails by sequence (no-change event ids stay reusable); cross-network replay is not shown;

### D28-leg-mapping — baris v2 115, lama unik 1x, delta +25

Lama:
> both `o5` conditions, cooldown and approval slots are judged per leg once (no #31 spend-total update defined), no custom inputs;

Baru:
> legs judged in order under both `o5` maps (a close refusal redirects, not stops; `i16` only if active and parent-frozen; no #31 total), no custom inputs;

### D29-reads — baris v2 115, lama unik 1x, delta +36

Lama:
> capability, account and record reads are above.

Baru:
> reads above; no closed status/last execution, lifetime total or canonical schedule.

### D30-credit-classes — baris v2 115, lama unik 1x, delta +40

Lama:
> Credit classes are final transfer credits only; parked, rule-made, fee-beneficiary, faucet, genesis, create and top-up movements run no credit step.

Baru:
> Final transfers only (user_tx, released approval/retractable, may defer/lock; no #36 claim); parked, retracted, rule-made, fee-beneficiary, faucet, genesis, create, top-up: no credit step.

### D31-removal — baris v2 115, lama unik 1x, delta +23

Lama:
> removal by text-written close or credit-text replacement under #33 judging.

Baru:
> no owner removal: text close or kind-13 replacement only (no credit removal), main judging/escape.

### D32-monthly — baris v2 115, lama unik 1x, delta +1

Lama:
> as written the monthly text is malformed on a wake block at or after its next due date (`o125 <= i5`), and a 1–499 balance closes with no leg, failing exact spend and never closing; the grant's short pre-deadline wake likewise.

Baru:
> as written its paying branch (>= 500) is malformed at/after the next due date (`o125 <= i5`); a 1–499 no-leg close fails exact spend except provisional equality `i118 = i106 + i107`; the grant's short pre-deadline wake likewise.

### D33-no-input — baris v2 117, lama unik 1x, delta +23

Lama:
> and whether the engine steps every fragment text on every vector, fresh or sequential;

Baru:
> a text simplified to no inputs failing the pinned wrapper, other texts/vectors unproven, fresh or sequential;

### D34-documentation — baris v2 117, lama unik 1x, delta +0

Lama:
> miner change, activation and exact Docker image as implementation-gate items after approval;

Baru:
> miner change, activation, exact Docker image and documentation as gate items after approval;

### D35-starvation — baris v2 49, lama unik 1x, delta +8

Lama:
> a permanently refusing text locks it until replaced, stated v1 behaviour;

Baru:
> permanently refusing texts lock them and can starve later credits until replaced;

### D36-missing-output — baris v2 45, lama unik 1x, delta +13

Lama:
> a sound engine returns it or fails.

Baru:
> a missing mentioned output is an engine failure.

### D37-raw-cap — baris v2 73, lama unik 1x, delta +33

Lama:
> canonical body at most 8,192 bytes,

Baru:
> canonical body at most 8,192 bytes (main's raw `rule_text` cap too),

### D38-credit-both-o5 — baris v2 115, lama unik 1x, delta +4

Lama:
> credit legs pass the owner's `o5` and stamp last-transfer

Baru:
> credit legs pass both `o5` conditions and stamp last-transfer

### D39-refused-before-running+spawn-presented-only — baris v2 27 — lama unik 1x, delta +0

Lama:
> Included but refused before running, fee and sequence consumed, no step or outcome: a top-up or presented event naming a closed or unknown holding, a top-up pushing the reserve past 16,777,215, a duplicate presented key, a presented step at the key cap, and one naming a holding spawned earlier that block.

Baru:
> Included and accepted but refused before running, fee/sequence consumed, no step/outcome: a top-up or presented event naming a closed or unknown holding, a top-up pushing the reserve past 16,777,215, a duplicate presented key, a presented step at the key cap or naming a holding spawned earlier that block.

### D40-fee-settlement-order — baris v2 29 — lama unik 1x, delta +26

Lama:
> An included transaction passing envelope checks increments the sequence and is charged its fee whether its step applies, is refused, or is refused before running, so it cannot replay under the same sequence. A hard envelope reject — structure, signature, sequence, expiry, fee above `fee_limit`, insufficient balance for fee plus any top-up — charges no fee, runs no step, consumes no sequence.

Baru:
> An included transaction accepted after fee settlement increments sequence and pays its fee whether its step applies or is refused, even before running, so it cannot replay. A hard envelope reject (structure/signature/sequence/expiry) charges no fee, runs no step, consumes no sequence; fee settlement follows execution, as main: fee above `fee_limit` or short fee/applied-top-up balance hard-rejects it, no fee/sequence.

### D41-recheck-72 — baris v2 77, lama unik 1x, delta +0

Lama:
> 64 recheck steps

Baru:
> 72 recheck steps

### D42-accepted-presentation+T-D2+T-sweep3-4 — baris v2 81 — lama unik 1x, delta -78

Lama:
> , a stated v1 choice. Hard-reject envelope and fee-query work is unpaid, as on main; an envelope-passing refused presentation pays. A wake debits the holding's reserve by the `o9` from one dedicated fee query with the owner as sender, same map, no custom inputs or approval slots, to the ordinary fee beneficiary; that amount is `i118`. `o8` is not charged for a wake. One install fee buys no step every block forever.

Baru:
> . Hard-reject envelope and fee-query work is unpaid, as on main; an accepted refused presentation pays. A wake debits the holding's reserve by the `o9` from one dedicated fee query with the owner as sender, same map, no custom inputs or approval slots, to the ordinary fee beneficiary; that amount is `i118`. `o8` is not charged for a wake.

### D43-unstepped-cohort — baris v2 69 — lama unik 1x, delta +0

Lama:
> fee-short leaves consuming no step or distinct slot

Baru:
> unstepped leaves consuming no step or distinct slot

### D44-last-committed+T-D1 — baris v2 99 — lama unik 1x, delta -20

Lama:
> its last step that ran, as `S2` state under `holdings_hash`. `1` applied; `2` applied presented, no change, no key, no backoff reset; `3` refused; `4` discarded provisional, fee `0` in every class. A refused normal wake records exactly its `i118`; a refused presented step `0`. An applied close prunes the holding, so no live holding carries a close outcome. Reasons in validation order: `0` none, `1` reserved and never recorded (a fragment step always has a packet, so an engine refusal is no verdict; a stored `1` is non-canonical), `2` malformed, `3` balance or exact spend, `4` arming reserve short, `5` leg refused by `o5` on a non-closing packet, `6` provisional not closing; a discarded provisional carries `2`–`4` or `6`, never `5`. Only a step that runs consumes an index and updates the field: screening, re-screen to dormancy, top-up, pre-step refusal, admission, preview and simulation update nothing. A credit step stores none; a new holding starts at `0`; a failed create is on its request. The RPC returns `null` exactly for `0`, otherwise named outcome/cause/reason (`applied`, `applied_no_change`, `refused`, `discarded_provisional`; `presented`, `wake`; `none`, `malformed_packet`, `balance_or_exact_spend`, `arming_reserve_short`, `leg_policy_refused`, `provisional_not_closing`), decimal-string `height`, `step_index`, `fee_debited`, and exactly one of `event_id` or `wake_value`. A zero-movement close leaves no outcome trace, stated v1 behaviour.

Baru:
> its last committed step, as `S2` state under `holdings_hash`. `1` applied; `2` applied presented, no change, no key, no backoff reset; `3` refused; `4` discarded provisional, fee `0` in every class. A refused normal wake records exactly its `i118`; a refused presented step `0`. An applied close prunes the holding, so no live holding carries a close outcome. Reasons in validation order: `0` none, `1` reserved and never recorded (a fragment step always has a packet, so an engine refusal is no verdict; a stored `1` is non-canonical), `2` malformed, `3` balance or exact spend, `4` arming reserve short, `5` leg refused by `o5` on a non-closing packet, `6` provisional not closing; a discarded provisional carries `2`–`4` or `6`, never `5`. Only a step that runs consumes an index and updates the field: screening, re-screen to dormancy, top-up, pre-step refusal, admission, preview and simulation update nothing. A credit step stores none; a new holding starts at `0`; a failed create is on its request. The RPC returns `null` exactly for `0`, otherwise named outcome/cause/reason (`applied`, `applied_no_change`, `refused`, `discarded_provisional`; `presented`, `wake`; `none`, `malformed_packet`, `balance_or_exact_spend`, `arming_reserve_short`, `leg_policy_refused`, `provisional_not_closing`), decimal-string `height`, `step_index`, `fee_debited`, and exactly one of `event_id` or `wake_value`. A zero-movement close leaves no outcome trace.

### D45-user-tx-credit-cap+sweep4-A2+T-D3+T-sweep3-5 — baris v2 53 — lama unik 1x, delta +170

Lama:
> Credit steps run only for final credits: a retractable transfer or approval request runs none while parked, its release being the final credit; holdings add no parked transfer and consume no #76 hold cap. Rule-made credits are final and start no further credit step, so a leg is no arrival step and a payer-rule payment bypasses the recipient's arrival rule — a stated limit. A chain therefore ends in one transaction.

Baru:
> Credit steps run only for final credits; a `user_tx` credit-text amount above 16,777,215 reaching credit staging hard-rejects its transaction consuming no step/slot/distinct text, never invalidating the block for budget (main apply: <2^256; approval/retractable capped): a retractable transfer or approval request runs none while parked, its release being the final credit; holdings add no parked transfer and consume no #76 hold cap. Rule-made credits are final and start no further credit step, so a leg is no arrival step and a payer-rule payment bypasses the recipient's arrival rule.

### D46-probe-release+T-D5+T-D16+T-sweep3-1/3 — baris v2 75 — lama unik 1x, delta -157

Lama:
>  That is worse than the about-28 s text under another screen here. Observations, not a bound or the slowest admissible text; no operator cap from samples (far shorter texts took tens of seconds; none measured safe, and no screen is a time bound). The meter and gate below are load-bearing. `get_interpreter`, `get_inputs_for_step` and `step` take no budget, return no work report. `tref_count()` is readable but is live interned nodes; `tref-budget` is checked only on entry, a started call runs to completion and may overshoot, and the node profile sets it to `0`. Old-engine probe: build `+1674` live nodes, one step `-1257`, same build again `+445` — negative and history-dependent, not a meter. `qlt-cells-budget` is an internal threshold that leaves a decision open, the profile's other node caps not verified one by one; the engine and worker timeouts are wall-clock, and an exhausted internal time budget turns the call into an error, which is why a payment refusal above is no verdict. The meter this design needs is an engine change, specified here, values unmeasured: a per-call work vector — interned tree nodes newly created (a monotone counter on the intern path, not the live count), BDD nodes newly created, and algebra/solver queries with their term sizes — aborted inside the call when any component passes its cap, returning a work-exhausted result distinct from unsat, refusal and timeout, caches cleared as on the time-budget path. Post-hoc accounting does not protect the first slow build. One hole: cvc5 internal work tau cannot count, and engine code warns a cvc5 resource limit can report plain `sat` for unsat; a full bound needs an engine answer there. Registration requires the built text and one all-zero-vector step under that cap once it exists — no proof for other vectors — a text not shown under it not registered

Baru:
>  Observations, not a bound or the slowest admissible text; no operator cap from samples. `get_interpreter`, `get_inputs_for_step` and `step` take no budget, return no work report. `tref_count()` is readable but is live interned nodes; `tref-budget` is checked only on entry, a started call runs to completion and may overshoot, and the node profile sets it to `0`. Old-engine probe: build `+1674` live nodes, one step `-1257`, same build again `+445` — negative and history-dependent, not a meter. `qlt-cells-budget` is an internal threshold that leaves a decision open, the profile's other node caps not verified one by one; the engine and worker timeouts are wall-clock, and an exhausted internal time budget turns the call into an error, which is why a payment refusal above is no verdict. The meter this design needs is an engine change, specified here, values unmeasured: a per-call work vector — interned tree nodes newly created (a monotone counter on the intern path, not the live count), BDD nodes newly created, and algebra/solver queries with their term sizes — aborted inside the call when any component passes its cap, returning a work-exhausted result distinct from unsat, refusal and timeout, caches cleared as on the time-budget path. One hole: cvc5 internal work tau cannot count, and engine code warns a cvc5 resource limit can report plain `sat` for unsat; a full bound needs an engine answer there. Registration requires the built text and one all-zero-vector step under that cap once it exists — no proof for other vectors — build/probe work-exhausted/wrapper error or a probe refused on recheck too failing its release recorded, no text installed; overrun/crash local

### D47-payment-identity-bytes+sweep5-A1+sweep6-A1 — baris v2 33 — lama unik 1x, delta +165

Lama:
> Amounts are `bv[24]`, addresses `bv[384]` (not `bv[512]`),

Baru:
> Amounts are `bv[24]`, addresses `bv[384]` (not `bv[512]`), payment account identity those 48 bytes (case-variant recipients/actors match; step/wake-fee credits, owner reads and stamp lowercase hex; envelope/debits as main),

## Pangkasan design

### T-D4 — baris v2 93, lama unik 1x, delta -23

Lama:
> No wake cursor exists. 

Baru:
> (dihapus)

### T-D6 — baris v2 117, lama unik 1x, delta -35

Lama:
> ; implementation waits for approval.

Baru:
> .

### T-D7 — baris v2 11, lama unik 1x, delta -28

Lama:
>  I claim no credit for that.

Baru:
> (dihapus)

### T-D8 — baris v2 17, lama unik 1x, delta -90

Lama:
>  A holding's text is immutable: policy change means a text-written close or a new holding.

Baru:
> (dihapus)

### T-D9 — baris v2 27, lama unik 1x, delta -58

Lama:
>  Out-of-range type fields are hard envelope rejects below.

Baru:
> (dihapus)

### T-D10 — baris v2 13, lama unik 1x, delta -69

Lama:
> , so my old absent defaults were wrong and totalization replaces them

Baru:
> (dihapus)

### T-D11 — baris v2 13, lama unik 1x, delta -32

Lama:
> T has no period-start register; 

Baru:
> (dihapus)

### T-D12 — baris v2 113, lama unik 1x, delta -57

Lama:
>  Allowance, window and refund are T's text and registers.

Baru:
> (dihapus)

### T-D13 — baris v2 105, lama unik 1x, delta -74

Lama:
> Inclusion does not prove completeness, nor does a node's label. The header therefore also carries

Baru:
> The header also carries

### T-D14 — baris v2 105, lama unik 1x, delta -87

Lama:
>  A retained block is thus settled from header and receipt; past retention it cannot be.

Baru:
> (dihapus)

### T-D17 — baris v2 51, lama unik 1x, delta -24

Lama:
> Schedule is rule state. 

Baru:
> (dihapus)

### T-D18 — baris v2 97, lama unik 1x, delta -20

Lama:
> ; it decides nothing.

Baru:
> .

### T-D19 — baris v2 43, lama unik 1x, delta -40

Lama:
> , and amounts alone are never the packet.

Baru:
> .

### T-D20 — baris v2 89, lama unik 1x, delta -37

Lama:
> A dormant holding triggers no block. 

Baru:
> (dihapus)

### T-D21 — baris v2 103, lama unik 1x, delta -45

Lama:
>  An empty block carries the fixed empty root.

Baru:
> (dihapus)

### T-D23 — baris v2 39, lama unik 1x, delta -69

Lama:
> Owner and origin are both in the preimage though v1 sets them equal. 

Baru:
> (dihapus)

### T-D24 — baris v2 39, lama unik 1x, delta -56

Lama:
>  — Alice paying Bob spawns Bob's holding with origin Bob.

Baru:
> .

### T-D25 — baris v2 87, lama unik 1x, delta -51

Lama:
>  A never-closing holding is ended by nothing in v1.

Baru:
> (dihapus)

### T-D26 — baris v2 89, lama unik 1x, delta -41

Lama:
> ; a 64-block backoff is about 128 s there.

Baru:
> .

### T-D28 — baris v2 89, lama unik 1x, delta -21

Lama:
> ; nobody signs a wake.

Baru:
> .

### T-D29-sweep4-2 — baris v2 25, lama unik 1x, delta -36

Lama:
>  — a stated v1 limit on spawn chains

Baru:
> (dihapus)

## Edit record

### R01-Os — baris v2 7, lama unik 1x, delta +69

Lama:
> so the linked unit was effectively `-O3`, the ten generated tau-lang parser units are upstream `-O0`, and the other linked tau-lang, parser-SDK and nanobind Release units are `-O3`.

Baru:
> so the linked unit was effectively `-O3`; the ten generated tau-lang parser units are upstream `-O0`; the `tau_nanobind.cpp` unit has `-O3` then `-Os` (effectively `-Os`); other linked tau-lang, parser-SDK and nanobind-static Release units are `-O3`.

### R02-driver-deviations-1 — baris v2 27, lama unik 1x, delta -4

Lama:
> with two stated driver deviations:

Baru:
> with stated driver deviations:

### R03-driver-deviations-2 — baris v2 27, lama unik 1x, delta +117

Lama:
> its parser accepts some spacing and parenthesis variants the design's exact forms refuse; every text run is in the design grammar.

Baru:
> its parser accepts some spacing/parenthesis/leading-zero/Unicode-digit variants the design refuses, takes canonical bodies as given, refuses some in-grammar extremes (long `!` chains, 5,000-digit decimals); every text run is in the design grammar.

### R04-short-close — baris v2 38, lama unik 1x, delta +28

Lama:
> so a node would refuse them on exact spend, as the design states;

Baru:
> so a node would refuse them on exact spend, provisional equality aside, as the design states;

### R05-leg-table — baris v2 74, lama unik 1x, delta +7

Lama:
> at most 512 distinct leg maps / block (64 x 8): 512 shared-spec `_step`s + 512 owner-clause evaluations;

Baru:
> at most 512 legs / block (64 x 8), no cross-leg cache: 512 shared-spec `_step`s + 512 owner-clause evaluations;

### R06-drain — baris v2 90, lama unik 1x, delta +57

Lama:
> Cohort figures are the `F = 0` case.

Baru:
> Cohort figures are `F = 0`; these/rate/scale count first-attempt applies (refusals back off).

### R07-gate-no-input — baris v2 113, lama unik 1x, delta +53

Lama:
> including my stress shapes above;

Baru:
> including my stress shapes above, a text simplified to no inputs and a long `!` chain;

### R08-rerun-flags — baris v2 117, lama unik 1x, delta +247

Lama:
> with `TAU_PYTHON_VERSION` matching the interpreter (that upstream command was not the one run here; the local deviations are above).

Baru:
> plus `-DTAU_PYTHON_VERSION=<major.minor> -DPython_EXECUTABLE=<python>` (not the command run here; deviations above). Module dir `<tau-lang>/build-Release/bindings/python/nanobind` (image: `/app` prefix, checkout `/app/tau-testnet`); `load_tau_module()` prefers sibling `tau-lang`, can override the argument — use it or no sibling; check first `module_file` (second records none).

### R09-timeouts — baris v2 117, lama unik 1x, delta +100

Lama:
> The first prints one `RESULT` JSON object per text and asserts its named expected outputs, named cases optionally after the paths; the second imports the first, runs boundaries, totalized texts, stress texts and rechecks under a 180 s per-subprocess timeout, and writes `strengthening-results.json` beside itself. An asserted mismatch exits non-zero; a stress timeout, error or refusal and a recheck timeout or error are instead recorded in the JSON (none occurred in the run above), and recheck outputs are not re-asserted.

Baru:
> The first runs each case in a subprocess (600 s), prints one `RESULT` JSON per text, asserts named outputs (cases optionally after paths); timeout/mismatch exits non-zero. The second imports it, screens boundaries in the parent, runs original/totalized/stress/recheck jobs in subprocesses (180 s each default). Original/totalized timeout/error or any mismatch exits non-zero before a new `strengthening-results.json` beside itself; stress timeout/error/refusal and recheck timeout/error are JSON-recorded, pass line still possible at exit 0 — read completion from JSON statuses (none above); recheck outputs not re-asserted.

### R10-recheck-72 — baris v2 77, lama unik 1x, delta +0

Lama:
> 64 recheck steps

Baru:
> 72 recheck steps

### R11-F-unstepped — baris v2 99 — lama unik 1x, delta +0

Lama:
> `F` fee-short entries screened first:

Baru:
> `F` unstepped entries screened first:

## Pangkasan record

### T-R1 — baris v2 54, lama unik 1x, delta -52

Lama:
>  A recheck of a slow text pays its slow build again.

Baru:
> (dihapus)

### T-R2 — baris v2 23, lama unik 1x, delta -71

Lama:
>  That is why the design totalizes instead of defaulting absent streams.

Baru:
> (dihapus)

### T-R3 — baris v2 101, lama unik 1x, delta -39

Lama:
>  The constants do not serve that scale.

Baru:
> (dihapus)
