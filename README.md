Berikut adalah katalog lengkap Web Service API E-Klaim (Build 5.10.x) beserta seluruh contoh format JSON dan penjelasan parameter sesuai dengan dokumen aslinya, tanpa diringkas.

---

# KATALOG PENGGUNAAN API WEB SERVICE E-KLAIM

## INFORMASI ENDPOINT DAN KEAMANAN

Web Service Aplikasi E-Klaim ini dapat diakses pada endpoint:
`http://alamat_server_aplikasi/E-Klaim/ws.php`

**Catatan Keamanan (Enkripsi/Dekripsi):**

- Semua data yang dikirim melalui _request_ dan _response_ (kecuali saat menggunakan `mode=debug`) harus selalu terenkripsi menggunakan _Encryption Key_ yang di-generate melalui aplikasi E-Klaim.
- Format data sebelum enkripsi dan sesudah dekripsi adalah format JSON.
- Header HTTP wajib menggunakan: `Content-Type: application/x-www-form-urlencoded`
- Khusus untuk semua field dalam object `metadata` sifatnya adalah **mandatory** (wajib).

### Struktur Response Default (Jika Sukses)

Kecuali dinyatakan lain didalam penjelasan method, response untuk setiap method jika berhasil adalah sebagai berikut:

```json
{
  "metadata": {
    "code": 200,
    "message": "OK"
  }
}
```

### Struktur Response Default (Jika Error)

Contoh format jika terjadi kesalahan/error:

```json
{
  "metadata": {
    "code": 400,
    "message": "Nomor SEP terduplikasi",
    "error_no": "E2003"
  },
  "duplicate": [
    {
      "nama_pasien": "TEST PASIEN",
      "nomor_rm": "3849988",
      "tgl_masuk": "2016-12-19 21:10:07"
    },
    {
      "nama_pasien": "TEST TEST",
      "nomor_rm": "3887726",
      "tgl_masuk": "2016-12-23 04:48:53"
    }
  ]
}
```

---

## DAFTAR METHOD WEB SERVICE

### 1. Membuat klaim baru (dan registrasi pasien jika belum ada)

**Request Body:**

```json
{
  "metadata": {
    "method": "new_claim"
  },
  "data": {
    "nomor_kartu": "0000668870001",
    "nomor_sep": "0001R0016120507422",
    "nomor_rm": "123-45-67",
    "nama_pasien": "NAMA TEST PASIEN",
    "tgl_lahir": "1940-01-01 02:00:00",
    "gender": 2
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "patient_id": 453,
    "admission_id": 1,
    "hospital_admission_id": 678
  }
}
```

**Response jika ada duplikasi nomor SEP:**

```json
{
  "metadata": {
    "code": 400,
    "message": "Duplikasi nomor SEP",
    "error_no": "E2007"
  },
  "duplicate": [
    {
      "nama_pasien": "TEST PASIEN",
      "nomor_rm": "3849988",
      "tgl_masuk": "2016-12-19 21:10:07"
    },
    {
      "nama_pasien": "TEST TEST",
      "nomor_rm": "3887726",
      "tgl_masuk": "2016-12-23 04:48:53"
    }
  ]
}
```

- **Mandatory:** `nomor_kartu`, `nomor_sep`, `nomor_rm`, `nama_pasien`, `tgl_lahir`, `gender`
- **Keterangan parameter:**
  - `nomor_kartu`: Nomor Kartu peserta JKN
  - `nomor_sep`: Nomor SEP. Khusus pasien jenis berikut, Nomor SEP diperoleh dari method "generate_claim_number" (no. 32). Jenisnya yaitu: JAMINAN COVID-19, JAMINAN KIPI, JAMINAN BAYI BARU LAHIR, JAMINAN CO-INSIDENSE.
  - `nomor_rm`: Nomor rekam medis pasien
  - `nama_pasien`: Nama lengkap pasien
  - `tgl_lahir`: Tanggal lahir pasien dengan format "YYYY-MM-DD hh:mm:ss"
  - `gender`: Jenis kelamin, diisi 1 = Laki-laki, 2 = Perempuan

---

### 2. Update data pasien

**Request Body:**

```json
{
  "metadata": {
    "method": "update_patient",
    "nomor_rm": "123-45-67"
  },
  "data": {
    "nomor_kartu": "0000668800001",
    "nomor_rm": "123-45-76",
    "nama_pasien": "NAMA TEST PASIEN",
    "tgl_lahir": "1940-01-01 02:00:00",
    "gender": 2
  }
}
```

---

### 3. Hapus data pasien

**Request Body:**

```json
{
  "metadata": {
    "method": "delete_patient"
  },
  "data": {
    "nomor_rm": "123-45-67",
    "coder_nik": "123123123123"
  }
}
```

- **Mandatory:** `nomor_rm`, `coder_nik`
- **Keterangan parameter:**
  - `coder_nik`: NIK yang tersimpan pada data Personel Registration pada aplikasi E-Klaim. Coder harus terdaftar pada aplikasi E-Klaim. Jika belum terdaftar maka perlu didaftarkan melalui aplikasi E-Klaim.

---

### 4. Untuk mengisi/update data klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "set_claim_data",
    "nomor_sep": "0001R0016120507422"
  },
  "data": {
    "nomor_sep": "0001R0016120507422",
    "nomor_kartu": "233333",
    "tgl_masuk": "2023-01-25 12:55:00",
    "tgl_pulang": "2023-01-31 09:55:00",
    "cara_masuk": "gp",
    "jenis_rawat": "1",
    "kelas_rawat": "1",
    "adl_sub_acute": "15",
    "adl_chronic": "12",
    "icu_indikator": "1",
    "icu_los": "2",
    "ventilator_hour": "5",
    "ventilator": {
      "use_ind": "1",
      "start_dttm": "2023-01-26 12:55:00",
      "stop_dttm": "2023-02-26 17:50:00"
    },
    "upgrade_class_ind": "1",
    "upgrade_class_class": "vip",
    "upgrade_class_los": "5",
    "upgrade_class_payor": "peserta",
    "add_payment_pct": "35",
    "birth_weight": "0",
    "sistole": 120,
    "diastole": 70,
    "discharge_status": "1",
    "tarif_rs": {
      "prosedur_non_bedah": "300000",
      "prosedur_bedah": "20000000",
      "konsultasi": "300000",
      "tenaga_ahli": "200000",
      "keperawatan": "80000",
      "penunjang": "1000000",
      "radiologi": "500000",
      "laboratorium": "600000",
      "pelayanan_darah": "150000",
      "rehabilitasi": "100000",
      "kamar": "6000000",
      "rawat_intensif": "2500000",
      "obat": "100000",
      "obat_kronis": "1000000",
      "obat_kemoterapi": "5000000",
      "alkes": "500000",
      "bmhp": "400000",
      "sewa_alat": "210000"
    },
    "nomor_kartu_t": "nik",
    "bayi_lahir_status_cd": 1,
    "dializer_single_use": 0,
    "kantong_darah": 1,
    "alteplase_ind": 0,
    "apgar": {
      "menit_1": {
        "appearance": 1,
        "pulse": 2,
        "grimace": 1,
        "activity": 1,
        "respiration": 1
      },
      "menit_5": {
        "appearance": 2,
        "pulse": 2,
        "grimace": 2,
        "activity": 2,
        "respiration": 2
      }
    },
    "persalinan": {
      "usia_kehamilan": "22",
      "gravida": "2",
      "partus": "4",
      "abortus": "2",
      "onset_kontraksi": "induksi",
      "delivery": [
        {
          "delivery_sequence": "1",
          "delivery_method": "vaginal",
          "delivery_dttm": "2023-01-21 17:01:33",
          "letak_janin": "kepala",
          "kondisi": "livebirth",
          "use_manual": "1",
          "use_forcep": "0",
          "use_vacuum": "1",
          "shk_spesimen_ambil": "ya",
          "shk_lokasi": "tumit",
          "shk_spesimen_dttm": "2023-11-21 18:11:33"
        },
        {
          "delivery_sequence": "2",
          "delivery_method": "vaginal",
          "delivery_dttm": "2023-01-21 17:03:49",
          "letak_janin": "lintang",
          "kondisi": "livebirth",
          "use_manual": "1",
          "use_forcep": "0",
          "use_vacuum": "0",
          "shk_spesimen_ambil": "tidak",
          "shk_alasan": "akses-sulit"
        }
      ]
    },
    "tarif_poli_eks": "100000",
    "nama_dokter": "RUDY, DR",
    "kode_tarif": "AP",
    "payor_id": "3",
    "payor_cd": "JKN",
    "cob_cd": "0001",
    "coder_nik": "123123123123"
  }
}
```

- **Mandatory:** `coder_nik`
- **Keterangan parameter:**
  - `tgl_masuk`: Tanggal masuk pasien untuk episode perawatan yang diklaim.
  - `tgl_pulang`: Tanggal pulang.
  - `cara_masuk`: gp = Rujukan FKTP, hosp-trans = Rujukan FKRTL, mp = Rujukan Spesialis, outp = Dari Rawat Jalan, inp = Dari Rawat Inap, emd = Dari Rawat Darurat, born = Lahir di RS, nursing = Rujukan Panti Jompo, psych = Rujukan dari RS Jiwa, rehab = Rujukan Fasilitas Rehab, other = Lain-lain.
  - `jenis_rawat`: 1 = rawat inap, 2 = rawat jalan.
  - `kelas_rawat`: 3 = Kelas 3, 2 = Kelas 2, 1 = Kelas 1. (Untuk pasien rawat jalan, nilai 3 = regular, 1 = eksekutif).
  - `adl_sub_acute`: Activities of Daily Living Score untuk pasien sub acute, nilainya 12 s/d 60.
  - `adl_chronic`: Activities of Daily Living Score untuk pasien chronic nilainya 12 s/d 60.
  - `icu_indicator`: Jika pasien masuk ICU maka diisi "1" (satu). Jika tidak ada diisi "0" (nol).
  - `icu_los`: Jumlah hari rawat di ICU.
  - `ventilator_hour`: Jumlah jam pemakaian ventilator jika di ICU.
  - `ventilator`: `use_ind`: 1 = ada pemakaian, 0 = tidak ada. `start_dttm`: waktu mulai, `stop_dttm`: waktu selesai (format yyyy-mm-dd hh:mm:ss).
  - `upgrade_class_ind`: "1" jika ada naik kelas, "0" jika tidak.
  - `upgrade_class_class`: kelas_1, kelas_2, vip, vvip (vvip tidak berlaku semenjak 24 Januari 2024 merujuk KMK 3 2023).
  - `upgrade_class_los`: format integer lama hari rawat yang naik kelas.
  - `add_payment_pct`: koefisien tambahan biaya khusus jika pasien naik ke kelas VIP.
  - `upgrade_class_payor`: diisi dengan "peserta", "pemberi_kerja", atau "asuransi_tambahan".
  - `payor_id` dan `payor_cd`: `payor_id` diisi dengan Payplan ID (contoh: 3), `payor_cd` diisi dengan Code (contoh: JKN). Mandatory sejak versi 5.4.11.
  - `coder_nik`: Mandatory. NIK yang disertakan haruslah sudah terdaftar sebagai NIK pada user di Aplikasi E-Klaim. Jika tidak terdaftar maka proses update akan gagal.
  - `discharge_status`: 1 = Atas persetujuan dokter, 2 = Dirujuk, 3 = Atas permintaan sendiri, 4 = Meninggal, 5 = Lain-lain.
  - `sistole & diastole`: Tekanan darah, dalam mmHg.
  - `dializer_single_use`: Khusus hemodialisa(CBG: N-3-15-0), diisi: "1" = single use, "0" = multiple use.
  - `apgar`: Terdiri dari dua bagian (menit_1 dan menit_5) dengan element: appearance, pulse, grimace, activity dan respiration (diisi 0, 1, atau 2). Diperhitungkan jika pasien umur <= 1 hari.
  - `persalinan`: Diperhitungkan ketika kondisi terpenuhi (pasien rawat inap dengan diagnosa persalinan). `usia_kehamilan` (minggu), `gravida` (jumlah kehamilan), `partus` (jumlah kelahiran), `abortus` (jumlah keguguran), `onset_kontraksi` (spontan, induksi, non_spontan_non_induksi).
  - `delivery`: Array object urutan kelahiran (`delivery_sequence`), metode (`vaginal`/`sc`), waktu (`delivery_dttm`), letak (`kepala`, `sungsang`, `lintang`), kondisi (`livebirth`, `stillbirth`), bantuan manual (`use_manual`: 0/1), forcep (`use_forcep`: 0/1), vacuum (`use_vacuum`: 0/1), spesimen SHK (`shk_spesimen_ambil`, `shk_lokasi`, `shk_alasan`, `shk_spesimen_dttm`).
  - `kantong_darah`: Jumlah kantong darah. Diperhitungkan jika kode CBG N-3-15-0, diagnosa D56.1, atau C91* - C95*.
  - `alteplase_ind`: Diisi 1 jika ada pemberian alteplase, 0 jika tidak. Dimunculkan ketika kode CBG G-4-14-\* (Kecederaan pembuluh darah otak dengan infark).
  - `tarif_rs`: Breakdown tarif (prosedur_non_bedah, prosedur_bedah, konsultasi, tenaga_ahli, keperawatan, penunjang, radiologi, laboratorium, pelayanan_darah, rehabilitasi, kamar, rawat_intensif, obat, obat_kronis, obat_kemoterapi, alkes, bmhp, sewa_alat).
  - `nomor_kartu_t`: Tambahan pasien Jaminan COVID-19. `nik` = NIK, `kitas`/`kitap` = KITAS/KITAP, `paspor` = Passport, `kartu_jkn` = Kartu JKN, `kk` = Nomor Kartu Keluarga.
  - `bayi_lahir_status_cd`: Diisi jika payor_id = 73 (Jaminan Bayi Baru Lahir). 1 = Tanpa Kelainan, 2 = Dengan Kelainan.
  - `kode_tarif`: Kelas tarif INA-CBG (Contoh: AP, AS, BP, BS, CP, CS, DP, DS, RSCM, RSJP, RSD, RSAB).
  - `cob_cd`: Jika klaim COB (Coordination of Benefit). Untuk tidak memilih/menghapus COB, diisi "#".

---

### 5. Set Diagnosa iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "idrg_diagnosa_set",
    "nomor_sep": "000R000TEST"
  },
  "data": {
    "diagnosa": "S71.0#S87.9#E11.9"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "idrg_diagnosa_set"
  },
  "data": {
    "string": "S71.0#S87.9#E11.9",
    "expanded": [
      {
        "code": "S71.0",
        "display": "Open wound of hip",
        "no": "1",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "S87.9",
        "display": "Crushing injury of unspecified parts of knee and leg (IM)",
        "no": "2",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "E11.9",
        "display": "Non-insulin-dependent diabetes mellitus without complications",
        "no": "3",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      }
    ]
  }
}
```

- **Keterangan:** Kode diagnosa akan di-check terhadap versi ICD-10-IM. Jika ada kode yang tidak terdaftar, maka kode tersebut tidak akan tersimpan.

---

### 6. Get Diagnosa iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "idrg_diagnosa_get"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "idrg_diagnosa_get"
  },
  "data": {
    "string": "S71.0#S87.9#E11.9",
    "expanded": [
      {
        "code": "S71.0",
        "display": "Open wound of hip",
        "no": "1",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "S87.9",
        "display": "Crushing injury of unspecified parts of knee and leg (IM)",
        "no": "2",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "E11.9",
        "display": "Non-insulin-dependent diabetes mellitus without complications",
        "no": "3",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      }
    ]
  }
}
```

---

### 7. Set Prosedur iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "idrg_procedure_set",
    "nomor_sep": "000R000TEST"
  },
  "data": {
    "procedure": "81.51#86.28+2#91.799"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "idrg_procedure_set"
  },
  "data": {
    "string": "81.51#86.28+2#91.799",
    "expanded": [
      {
        "code": "81.51",
        "display": "Total hip replacement",
        "multiplicity": 1,
        "no": "1",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "86.28",
        "display": "Nonexcisional debridement of wound, infection or burn",
        "multiplicity": 2,
        "no": "2",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "91.799",
        "display": "Other Microscopic examination of specimen from operative wound (IM)",
        "multiplicity": 1,
        "no": "3",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      }
    ]
  }
}
```

**Contoh hapus semua data prosedur:**

```json
{
  "metadata": {
    "method": "idrg_procedure_set",
    "nomor_sep": "000R000TEST"
  },
  "data": {
    "procedure": "#"
  }
}
```

**Contoh cara hapus semua data prosedur yang salah (tidak ada perubahan):**

```json
{
  "metadata": {
    "method": "idrg_procedure_set",
    "nomor_sep": "000R000TEST"
  },
  "data": {
    "procedure": ""
  }
}
```

- **Keterangan:**
  - Kode procedure akan dicheck terhadap versi ICD-9-IM.
  - Prosedur pada iDRG dapat dicatat berulang (multiplicity) dengan notasi `+` diikuti jumlahnya (misal: `86.22+2`).
  - Jika mengirimkan parameter tanpa isi `""`, berarti tidak ada perubahan. Untuk menghapus, gunakan tanda `#`.

---

### 8. Get Prosedur iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "inacbg_procedure_get"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "inacbg_procedure_get"
  },
  "data": {
    "string": "81.51#86.28#91.79",
    "expanded": [
      {
        "code": "81.51",
        "display": "Total hip replacement",
        "no": "1",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "86.28",
        "display": "Nonexcisional debridement of wound, infection, or burn",
        "no": "2",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "91.79",
        "display": "Microscopic examination of specimen from operative wound, Other microscopic examination",
        "no": "3",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      }
    ]
  }
}
```

---

### 9. Grouping iDRG Stage 1

**Request Body:**

```json
{
  "metadata": {
    "method": "grouper",
    "stage": 1,
    "grouper": "idrg"
  },
  "data": {
    "nomor_sep": "0001R0016120666662"
  }
}
```

- **Keterangan parameter:** `stage` : diisi "1" (satu), `grouper` : diisi "idrg"

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response_idrg": {
    "mdc_number": "18",
    "mdc_description": "Diseases and Disorders of the Musculoskeletal System and Connective Tissue",
    "drg_code": "1807119",
    "drg_description": "Hip Revision Proc.",
    "script_version": "1.0.32",
    "logic_version": "0.2.1806.202603311851",
    "cost_weight": "5.14",
    "sub_acute_weight": "0.00",
    "chronic_weight": "0.00",
    "total_cost_weight": "5.14",
    "nbr": "8037060",
    "status_cd": "normal",
    "topup_options": [
      {
        "code": "13031",
        "description": "Hip Implant",
        "type": "prosthesis",
        "cost_weight": "1.97019644"
      }
    ]
  }
}
```

**Jika hasil grouping adalah error:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response_idrg": {
    "mdc_number": "36",
    "mdc_description": "Ungroupable or Unrelated",
    "drg_code": "3600019",
    "drg_description": "Unrelated OR Procedures",
    "script_version": "1.0.29",
    "logic_version": "0.2.1747.202510161025",
    "cost_weight": "0.00",
    "sub_acute_weight": "0.00",
    "chronic_weight": "0.00",
    "total_cost_weight": "0",
    "nbr": "8037060",
    "status_cd": "normal"
  }
}
```

- Semua hasil grouping yang error pada idrg diawali dengan kode 36. Ketika hasil groupingnya error maka tombol final tidak boleh muncul sehingga tidak bisa lanjut koding INACBG.

---

### 10. Grouping iDRG Stage 2

**Request Body:**

```json
{
  "metadata": {
    "method": "grouper",
    "stage": "2",
    "grouper": "idrg"
  },
  "data": {
    "nomor_sep": "000R222TEST",
    "topup_codes": "13031"
  }
}
```

- **Keterangan parameter:**
  - `stage` : diisi "2" (dua)
  - `topup_codes` : diisi dengan code yang diperoleh dari grouping stage 1 pada segment `topup_options`. Untuk mengisi lebih dari satu, code-nya dijoin dengan tanda `#`.

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response_idrg": {
    "mdc_number": "18",
    "mdc_description": "Diseases and Disorders of the Musculoskeletal System and Connective Tissue",
    "drg_code": "1807119",
    "drg_description": "Hip Revision Proc.",
    "script_version": "1.0.32",
    "logic_version": "0.2.1806.202603311851",
    "cost_weight": "5.14",
    "sub_acute_weight": "0.00",
    "chronic_weight": "0.00",
    "total_cost_weight": "5.14",
    "nbr": "8037060",
    "status_cd": "normal",
    "topup": [
      {
        "code": "13031",
        "description": "Hip Implant",
        "type": "prosthesis",
        "cost_weight": "1.97019644"
      }
    ],
    "topup_options": [
      {
        "code": "13031",
        "description": "Hip Implant",
        "type": "prosthesis",
        "cost_weight": "1.97019644"
      }
    ]
  }
}
```

_Jika dari hasil grouper stage 1 tidak muncul parameter `topup_options`, maka tidak perlu melakukan grouper stage 2._

---

### 11. Finalisasi iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "idrg_grouper_final"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  }
}
```

_Finalisasi iDRG hanya dapat dilakukan ketika berhasil melakukan grouping iDRG._

---

### 12. Re-edit coding iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "idrg_grouper_reedit"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  }
}
```

---

### 13. Import Coding iDRG ke INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "idrg_to_inacbg_import"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "idrg_to_inacbg_import"
  },
  "data": {
    "diagnosa": {
      "string": "S71.0#S87.9#E11.9",
      "expanded": [
        {
          "code": "S71.0",
          "display": "Open wound of hip",
          "no": "1",
          "validcode": "1",
          "metadata": {
            "code": "200",
            "message": "Ok"
          }
        },
        {
          "code": "S87.9",
          "display": "Crushing injury of unspecified parts of knee and leg (IM)",
          "no": "2",
          "validcode": "0",
          "metadata": {
            "code": "400",
            "error_no": "E2101",
            "message": "IM tidak berlaku"
          }
        },
        {
          "code": "E11.9",
          "display": "Non-insulin-dependent diabetes mellitus without complications",
          "no": "3",
          "validcode": "1",
          "metadata": {
            "code": "200",
            "message": "Ok"
          }
        }
      ]
    },
    "procedure": {
      "string": "81.51#86.28#91.799",
      "expanded": [
        {
          "code": "81.51",
          "display": "Total hip replacement",
          "no": "1",
          "validcode": "1",
          "metadata": {
            "code": "200",
            "message": "Ok"
          }
        },
        {
          "code": "86.28",
          "display": "Nonexcisional debridement of wound, infection, or burn",
          "no": "2",
          "validcode": "1",
          "metadata": {
            "code": "200",
            "message": "Ok"
          }
        },
        {
          "code": "91.799",
          "display": "Other Microscopic examination of specimen from operative wound (IM)",
          "no": "3",
          "validcode": "0",
          "metadata": {
            "code": "400",
            "error_no": "E2101",
            "message": "IM tidak berlaku"
          }
        }
      ]
    }
  }
}
```

---

### 14. Set Diagnosa INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "inacbg_diagnosa_set",
    "nomor_sep": "000R000TEST"
  },
  "data": {
    "diagnosa": "S71.0#S87.0#E11.9"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "inacbg_diagnosa_set"
  },
  "data": {
    "string": "S71.0#S87.0#E11.9",
    "expanded": [
      {
        "code": "S71.0",
        "display": "Open wound of hip",
        "no": "1",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "S87.0",
        "display": "Crushing injury of knee",
        "no": "2",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "E11.9",
        "display": "Non-insulin-dependent diabetes mellitus without complications",
        "no": "3",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      }
    ]
  }
}
```

---

### 15. Set Prosedur INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "inacbg_procedure_set",
    "nomor_sep": "000R000TEST"
  },
  "data": {
    "procedure": "81.51#86.28#91.79"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok",
    "method": "inacbg_procedure_set"
  },
  "data": {
    "string": "81.51#86.28#91.79",
    "expanded": [
      {
        "code": "81.51",
        "display": "Total hip replacement",
        "no": "1",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "86.28",
        "display": "Nonexcisional debridement of wound, infection, or burn",
        "no": "2",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      },
      {
        "code": "91.79",
        "display": "Microscopic examination of specimen from operative wound, Other microscopic examination",
        "no": "3",
        "validcode": "1",
        "metadata": {
          "code": "200",
          "message": "Ok"
        }
      }
    ]
  }
}
```

---

### 16. Grouping INACBG Stage 1

**Request Body:**

```json
{
  "metadata": {
    "method": "grouper",
    "stage": 1,
    "grouper": "inacbg"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

- **Keterangan parameter:** `stage` : diisi "1" (satu), `grouper` : diisi "inacbg"

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response_inacbg": {
    "cbg": {
      "code": "M-1-04-I",
      "description": "PROSEDUR PADA SENDI TUNGKAI BAWAH (RINGAN)"
    },
    "base_tariff": "31713400",
    "tariff": "31713400",
    "kelas": "kelas_3",
    "inacbg_version": "5.10.5.202509291030",
    "status_cd": "normal"
  },
  "special_cmg_option": [
    {
      "code": "RR04Hip",
      "description": "Hip Implant",
      "type": "Special Prosthesis"
    },
    {
      "code": "RR04Knee",
      "description": "Knee Implant",
      "type": "Special Prosthesis"
    },
    {
      "code": "YY01",
      "description": "Hip Replacement / Knee Replacement",
      "type": "Special Procedure"
    }
  ]
}
```

**Jika hasil grouping adalah error:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response_inacbg": {
    "cbg": {
      "code": "X-0-13-X",
      "description": "ERROR: MALE WITH GROUPING CRITERIA NOT MET"
    },
    "kelas": "kelas_3",
    "inacbg_version": "5.10.5.202510071053",
    "status_cd": "normal"
  }
}
```

- Semua hasil grouping yang error pada inacbg diawali dengan kode X. Ketika hasil groupingnya error maka tombol grouping untuk stage 2 tidak boleh muncul.

---

### 17. Grouping INACBG Stage 2

Jika dari hasil Grouping Stage 1 terdapat pilihan `special_cmg_option`, maka silakan masukkan didalam field `special_cmg`. Jika pilihan lebih dari satu, tambahkan tanda `#` diantara kode.

**Request Body:**

```json
{
  "metadata": {
    "method": "grouper",
    "stage": "2",
    "grouper": "inacbg"
  },
  "data": {
    "nomor_sep": "0001R0016120666662",
    "special_cmg": "RR04#YY01"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response_inacbg": {
    "cbg": {
      "code": "M-1-04-I",
      "description": "PROSEDUR PADA SENDI TUNGKAI BAWAH (RINGAN)"
    },
    "base_tariff": "31713400",
    "tariff": "62812400",
    "special_cmg": [
      {
        "code": "YY-01-II",
        "description": "HIP REPLACEMENT / KNEE REPLACEMENT",
        "tariff": 13099000,
        "type": "Special Procedure"
      },
      {
        "code": "RR-04-III-Hip",
        "description": "HIP IMPLANT",
        "tariff": 18000000,
        "type": "Special Prosthesis"
      }
    ],
    "kelas": "kelas_3",
    "inacbg_version": "5.10.5.202509291030",
    "status_cd": "normal"
  },
  "special_cmg_option": [
    {
      "code": "RR04Hip",
      "description": "Hip Implant",
      "type": "Special Prosthesis"
    },
    {
      "code": "RR04Knee",
      "description": "Knee Implant",
      "type": "Special Prosthesis"
    },
    {
      "code": "YY01",
      "description": "Hip Replacement / Knee Replacement",
      "type": "Special Procedure"
    }
  ]
}
```

---

### 18. Finalisasi INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "inacbg_grouper_final"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  }
}
```

---

### 19. Re-edit coding INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "inacbg_grouper_reedit"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  }
}
```

---

### 20. Finalisasi Klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "claim_final"
  },
  "data": {
    "nomor_sep": "000R000TEST",
    "coder_nik": "123123123123"
  }
}
```

- **Mandatory:** `coder_nik`

---

### 21. Re-edit Klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "reedit_claim"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

---

### 22. Kirim online klaim kolektif (per hari) ke data center

**Request Body:**

```json
{
  "metadata": {
    "method": "send_claim"
  },
  "data": {
    "start_dt": "2016-01-07",
    "stop_dt": "2016-01-07",
    "jenis_rawat": "1",
    "date_type": "2"
  }
}
```

- **Mandatory:** `start_dt`, `stop_dt`
- **Keterangan parameter:**
  - `start_dt` : tanggal awal, format YYYY-MM-DD
  - `stop_dt` : tanggal akhir, format YYYY-MM-DD
  - `jenis_rawat` : 1 = ranap, 2 = rajal, 3 = ranap & rajal, default = 3
  - `date_type` : 1 = tanggal pulang, 2 = tanggal grouping, default = 1

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "data": [
      {
        "SEP": "0001R0016120666662",
        "tgl_pulang": "2016-01-07 15:00:00",
        "kemkes_dc_Status": "sent",
        "bpjs_dc_Status": "unsent"
      }
    ]
  }
}
```

---

### 23. Kirim online klaim individual ke data center

**Request Body:**

```json
{
  "metadata": {
    "method": "send_claim_individual"
  },
  "data": {
    "nomor_sep": "0001R0016120666662"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "data": [
      {
        "nomor_sep": "0001R0016120666662",
        "tgl_pulang": "2016-01-07 15:00:00",
        "kemkes_dc_status": "sent",
        "bpjs_dc_status": "unsent",
        "cob_dc_status": "sent"
      }
    ]
  }
}
```

**Jika terjadi error kegagalan pengiriman karena masalah koneksi:**

```json
{
  "metadata": {
    "code": 400,
    "message": "Error: Koneksi Gagal",
    "error_no": "E2029",
    "curl_error_no": 28,
    "curl_error_message": "Timeout was reached",
    "curl_error_constant": "CURLE_OPERATION_TIMEDOUT"
  }
}
```

---

### 24. Get data detail per klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "get_claim_data"
  },
  "data": {
    "nomor_sep": "0001R0016120666662"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "data": {
      "kode_rs": "0000000",
      "kelas_rs": "A",
      "kelas_rawat": 3,
      "kode_tarif": "AP",
      "jenis_rawat": 1,
      "tgl_masuk": "22/08/2025",
      "tgl_pulang": "25/08/2025",
      "cara_masuk": "gp",
      "tgl_lahir": "31/01/1992",
      "berat_lahir": "0",
      "gender": 2,
      "discharge_status": 1,
      "diagnosa": "O82.9",
      "procedure": "81.51",
      "diagnosa_inagrouper": "S71.0",
      "procedure_inagrouper": "81.51",
      "adl_sub_acute": 0,
      "adl_chronic": 0,
      "tarif_rs": {
        "prosedur_non_bedah": 300000,
        "prosedur_bedah": 20000000,
        "konsultasi": 300000,
        "tenaga_ahli": 200000,
        "keperawatan": 80000,
        "penunjang": 1000000,
        "radiologi": 500000,
        "laboratorium": 600000,
        "pelayanan_darah": 150000,
        "rehabilitasi": 100000,
        "kamar": 6000000,
        "rawat_intensif": 2500000,
        "obat": 100000,
        "obat_kronis": 1000000,
        "obat_kemoterapi": 5000000,
        "alkes": 500000,
        "bmhp": 400000,
        "sewa_alat": 210000
      },
      "sistole": "110",
      "diastole": "60",
      "los": "4",
      "icu_indikator": 0,
      "icu_los": "0",
      "ventilator_hour": "0",
      "upgrade_class_ind": "0",
      "upgrade_class_class": "",
      "upgrade_class_los": "0",
      "add_payment_pct": "0.0",
      "add_payment_amt": "0",
      "upgrade_class_payor": null,
      "nama_pasien": "TEST PASIEN",
      "nomor_rm": "R002188",
      "umur_tahun": 33,
      "umur_hari": "12257",
      "tarif_poli_eks": "0",
      "kantong_darah": 1,
      "alteplase_ind": 0,
      "apgar": {
        "menit_1": {
          "appearance": 1,
          "pulse": 2,
          "grimace": 1,
          "activity": 1,
          "respiration": 1
        },
        "menit_5": {
          "appearance": 2,
          "pulse": 2,
          "grimace": 2,
          "activity": 2,
          "respiration": 2
        }
      },
      "persalinan": {
        "usia_kehamilan": "22",
        "gravida": "2",
        "partus": "4",
        "abortus": "2",
        "onset_kontraksi": "induksi",
        "delivery": [
          {
            "delivery_sequence": "1",
            "delivery_method": "vaginal",
            "delivery_dttm": "2023-01-21 17:01:33",
            "letak_janin": "kepala",
            "kondisi": "livebirth",
            "use_manual": "1",
            "use_forcep": "0",
            "use_vacuum": "1",
            "shk_spesimen_ambil": "ya",
            "shk_lokasi": "tumit",
            "shk_spesimen_dttm": "2023-11-21 18:11:33"
          },
          {
            "delivery_sequence": "2",
            "delivery_method": "vaginal",
            "delivery_dttm": "2023-01-21 17:03:49",
            "letak_janin": "lintang",
            "kondisi": "livebirth",
            "use_manual": "1",
            "use_forcep": "0",
            "use_vacuum": "0",
            "shk_spesimen_ambil": "tidak",
            "shk_alasan": "akses-sulit"
          }
        ]
      },
      "nama_dokter": "DR. BUDI SANTOSO, SP.A",
      "nomor_sep": "000R000TEST",
      "nomor_kartu": "0001234999",
      "payor_id": "3",
      "payor_nm": "JKN",
      "coder_nm": "INACBG",
      "coder_nik": "00001",
      "patient_id": "1",
      "admission_id": "1",
      "hospital_admission_id": "1",
      "grouping_count": "5",
      "grouper": {
        "response_inacbg": {
          "cbg": {
            "code": "X-0-00-X",
            "description": "ERROR: NO CBG ASSIGN"
          },
          "kelas": "kelas_3",
          "inacbg_version": "5.10.5.202510071053",
          "status_cd": "normal"
        },
        "response_idrg": {
          "mdc_number": "33",
          "mdc_description": "Injuries, Poisonings and Toxic Effects of Drugs",
          "drg_code": "3303110",
          "drg_description": "Other OR Procedures for Injuries w/ No CC",
          "script_version": "1.0.29",
          "logic_version": "0.2.1747.202510161025",
          "cost_weight": "1.34",
          "sub_acute_weight": "0.00",
          "chronic_weight": "0.00",
          "total_cost_weight": "1.34",
          "nbr": "8037060",
          "status_cd": "final"
        }
      },
      "kemenkes_dc_status_cd": "unsent",
      "kemenkes_dc_sent_dttm": "-",
      "bpjs_dc_status_cd": "unsent",
      "bpjs_dc_sent_dttm": "-",
      "klaim_status_cd": "normal",
      "bpjs_klaim_status_cd": "-",
      "bpjs_klaim_status_nm": "-"
    }
  }
}
```

_Catatan: Parameter `diagnosa` dan `procedure` adalah parameter untuk coding INACBG sedangkan `diagnosa_inagrouper` dan `procedure_inagrouper` adalah parameter untuk coding iDRG._

---

### 25. Untuk mengambil status per klaim

Method ini membutuhkan Consumer ID dan Secret dari BPJS yang dikonfigurasikan di Setup SIMRS.

**Request Body:**

```json
{
  "metadata": {
    "method": "get_claim_status"
  },
  "data": {
    "nomor_sep": "0001R0016120666662"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "kdStatusSep": "40",
    "nmStatusSep": "40_Proses_Cabang"
  }
}
```

---

### 26. Hapus klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "delete_claim"
  },
  "data": {
    "nomor_sep": "0001R0016120666662",
    "coder_nik": "37234567890121"
  }
}
```

---

### 27. Cetak klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "claim_print"
  },
  "data": {
    "nomor_sep": "0001R0016120666662"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "data": "7c7uNsPO4uXsTpr9zCtiTrYdzMjmHxZIEjDobAoujnJvdO7UWTBeRr9wb8mtnd9+gnzForViUj6QtD9xVBTJFxz4N/DvR7IwT7RqdQ DsgFl5NnnWqZb/fNUKXQDQ+Q+e+yR48eo8bPF ... dst"
}
```

_Hasil "data" adalah file PDF yang ter-encode dengan Base64. Lakukan decode base64 untuk mendapatkan binary file PDF._

---

### 28. Pencarian diagnosa iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "search_diagnosis_inagrouper"
  },
  "data": {
    "keyword": "D63"
  }
}
```

- **Keterangan:** `keyword` diisi dengan kode, sebagian dari kode, atau sebagian dari nama diagnosa.

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "count": 4,
    "data": [
      {
        "description": "Anaemia in chronic diseases classified elsewhere",
        "code": "D63",
        "validcode": "0",
        "accpdx": "Y",
        "code_asterisk": "D63*",
        "asterisk": "1",
        "im": "0"
      },
      {
        "description": "Anaemia in neoplastic disease",
        "code": "D63.0",
        "validcode": "1",
        "accpdx": "N",
        "code_asterisk": "D63.0*",
        "asterisk": "1",
        "im": "0"
      },
      {
        "description": "Anaemia due to liver and endocrine disorders (IM)",
        "code": "D63.1",
        "validcode": "1",
        "accpdx": "N",
        "code_asterisk": "D63.1*",
        "asterisk": "1",
        "im": "1"
      },
      {
        "description": "Anaemia in other chronic diseases classified elsewhere",
        "code": "D63.8",
        "validcode": "1",
        "accpdx": "N",
        "code_asterisk": "D63.8*",
        "asterisk": "1",
        "im": "0"
      }
    ]
  }
}
```

---

### 29. Pencarian prosedur iDRG

**Request Body:**

```json
{
  "metadata": {
    "method": "search_procedures_inagrouper"
  },
  "data": {
    "keyword": "990"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "count": 16,
    "data": [
      {
        "description": "Perioperative autologous transfusion of whole blood or blood components",
        "code": "99.00",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of blood and blood components",
        "code": "99.0",
        "validcode": "0",
        "im": "0"
      },
      {
        "description": "Exchange transfusion",
        "code": "99.01",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of previously collected autologous blood",
        "code": "99.02",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Other transfusion of whole blood",
        "code": "99.03",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of packed cells",
        "code": "99.04",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of platelets",
        "code": "99.05",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of coagulation factors",
        "code": "99.06",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of other serum",
        "code": "99.07",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of blood expander",
        "code": "99.08",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Transfusion of other substance",
        "code": "99.09",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Insertion of non-drug-eluting peripheral (non-coronary) vessel stent(s)",
        "code": "39.90",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Uterine compression suture (B-Lynch) (IM)",
        "code": "69.90",
        "validcode": "1",
        "im": "1"
      },
      {
        "description": "Unspecified operation on bone injury, unspecified site",
        "code": "79.90",
        "validcode": "1",
        "im": "0"
      },
      {
        "description": "Microscopic examination of specimen from lower gastrointestinal tract and of stool, Microscopic ISH examination (IM)",
        "code": "90.990",
        "validcode": "1",
        "im": "1"
      },
      {
        "description": "Microscopic examination of specimen from unspecified site, Microscopic ISH examination (IM)",
        "code": "91.990",
        "validcode": "1",
        "im": "1"
      }
    ]
  }
}
```

---

### 30. Pencarian diagnosa INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "search_diagnosis"
  },
  "data": {
    "keyword": "D63"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "count": 2,
    "data": [
      ["Anaemia in other chronic diseases classified elsewhere", "D63.8"],
      ["Anaemia in neoplastic disease", "D63.0"]
    ]
  }
}
```

---

### 31. Pencarian prosedur INACBG

**Request Body:**

```json
{
  "metadata": {
    "method": "search_procedures"
  },
  "data": {
    "keyword": "990"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "count": 10,
    "data": [
      ["Transfusion of coagulation factors", "99.06"],
      ["Transfusion of other serum", "99.07"],
      ["Transfusion of blood expander", "99.08"],
      ["Transfusion of other substance", "99.09"],
      ["Transfusion of platelets", "99.05"],
      ["Transfusion of packed cells", "99.04"],
      ["Exchange transfusion", "99.01"],
      ["Transfusion of previously collected autologous blood", "99.02"],
      ["Other transfusion of whole blood", "99.03"],
      [
        "Perioperative autologous transfusion of whole blood or blood components",
        "99.00"
      ]
    ]
  }
}
```

---

### 32. Generate nomor pengajuan klaim

Method ini digunakan **sebelum** `new_claim` untuk pasien non-SEP. Nomor pengajuan klaim (`claim_number`) yang diperoleh digunakan untuk parameter `nomor_sep` di method `new_claim`.

**Request Body:**

```json
{
  "metadata": {
    "method": "generate_claim_number"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "claim_number": "0000000ICC25100002"
  }
}
```

**Contoh Request body yang salah (karena parameter `payor_id` sudah tidak diperlukan lagi):**

```json
{
  "metadata": {
    "method": "generate_claim_number"
  },
  "data": {
    "payor_id": "71"
  }
}
```

---

### 33. Validasi Nomor Register SITB

Validasi SITB mesti dilakukan ketika terdapat diagnosa TB pada INACBG, dengan kode antara lain: A15.\*, A16.\*, A17.\*, A18.\* atau A19.\*.

**Request Body:**

```json
{
  "metadata": {
    "method": "sitb_validate"
  },
  "data": {
    "nomor_sep": "0001R0016120666662",
    "nomor_register_sitb": "00000001"
  }
}
```

**Response (Jika Valid):**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "status": "VALID",
    "detail": "Nomor register valid (dan masuk dalam data klaim)"
  },
  "validation": {
    "data": [
      {
        "id": "00000001",
        "nama": "NAMA PASIEN TB",
        "nik": "3579999999990005",
        "jenis_kelamin_id": "2"
      }
    ],
    "success": true
  }
}
```

**Response (Jika Error):**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "response": {
    "status": "INVALID",
    "detail": "Nomor register tidak ditemukan"
  }
}
```

---

### 34. Membatalkan validasi Nomor Register SITB

**Request Body:**

```json
{
  "metadata": {
    "method": "sitb_invalidate"
  },
  "data": {
    "nomor_sep": "0001R0016120666662"
  }
}
```

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  }
}
```

---

## DAFTAR KODE ERROR PENTING

| No  | Kode  | Deskripsi                                                     |
| --- | ----- | ------------------------------------------------------------- |
| 1   | E2001 | Method tidak ada                                              |
| 2   | E2002 | Klaim belum final                                             |
| 3   | E2003 | Nomor SEP terduplikasi                                        |
| 4   | E2004 | Nomor SEP tidak ditemukan                                     |
| 5   | E2005 | NIK Coder masih kosong                                        |
| 6   | E2006 | NIK Coder tidak ditemukan                                     |
| 7   | E2007 | Duplikasi nomor SEP                                           |
| 8   | E2008 | Nomor RM tidak ditemukan                                      |
| 9   | E2009 | Klaim sudah final                                             |
| 10  | E2010 | Nomor SEP baru sudah terpakai                                 |
| 11  | E2011 | Klaim tidak bisa diubah/edit                                  |
| 12  | E2012 | Tanggal Pulang mendahului Tanggal Masuk                       |
| 16  | E2016 | CBG Code invalid, tidak bisa final                            |
| 17  | E2017 | Klaim belum di-grouping                                       |
| 29  | E2029 | Error : Koneksi gagal                                         |
| 30  | E2030 | Error : Parameter tidak lengkap                               |
| 31  | E2031 | Error : Key Mismatch                                          |
| 64  | E2063 | Error: Gagal final. Hasil INA Grouper tidak valid.            |
| 67  | E2066 | Error: Gagal final. Pasien dengan TB belum ada validasi SITB. |
