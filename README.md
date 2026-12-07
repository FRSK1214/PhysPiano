# PhysPiano

C++17 で書いた物理モデリング方式のアコースティック・ピアノ音源です。
サンプル音源は読み込まず、弦・ハンマー・ダンパー・響板の振る舞いを計算して音を合成します。
ライブラリ（C API）、スタンドアロン音源、MIDI → WAV / MP3 変換ツール、VST2 / VST3 プラグインが同じエンジンを共有しています。

![PhysPiano スタンドアロン音源](physPianoStandaloneUI.png)

*スタンドアロン音源 `physpiano_synth`（バージョン 0.5）*

## 主な機能

- **2 種類のエンジン** — 既定のモーダル合成エンジンと、デジタル導波管（waveguide）エンジン。モーダル側は 2 つの弦振動方向、phantom partial、共鳴（sympathetic resonance）、合成した響板を含みます。
- **ハンマーモデル** — 非線形なハンマーをユニゾン弦のモードと連成させて打弦を計算。ベロシティに応じて接触時間・打弦ノイズ・高次倍音のバランスが変わります。
- **弦の特性** — 剛性によるインハーモニシティ（分散）、ユニゾンのわずかなデチューン、音域ごとの減衰時間、ダンパー、サステイン／ソステヌートのペダル。
- **強弱に応じたハンマー** — ソフト（ppp）とハード（fff）のハンマー硬さを別々に設定でき、ベロシティに応じて補間されます。5 点のベロシティカーブも編集できます。
- **エンベロープ** — アタック、ディケイ、リリース、打弦ノイズの量を調整できます。
- **4 ウェイ・ラウンドロビン** — 同じ鍵を連打したときに、剛性・調律・ノイズのシードが少しずつ異なる 4 つの状態を順に使います。
- **ピークリミッター** — ステレオ連動のルックアヘッド・リミッター。密集した和音や大きいゲイン設定でもクリップしにくくしています。
- **4 つの音色プリセット** — Concert Grand / Bright Grand / Viennese Imperial / Vintage Upright。既存の楽器の性格を手作業で調整して寄せた近似で、実測値ではありません。
- **ボイス管理** — 同時発音数は 16〜256。上限を超えたときや CPU 負荷が高いときは、いちばん小さい音からフェードアウトして発音数を調整します。
- **入出力** — リアルタイムの C API（イベント送信 → float ブロック書き出し）と、イベント列 / MIDI ファイルからのオフライン書き出し。WAV は 16 / 24 bit PCM と 32 bit float、MP3 は Windows の Media Foundation 経由。
- **MIDI** — フォーマット 0 / 1、テンポマップ、Note On/Off、CC64（サステイン）、CC66（ソステヌート）、CC120 / 121 / 123 に対応。ピッチベンドは受け取りますが現在は反映していません。
- **音律** — Scala `.scl` ファイルを読み込め、基準音（中心音）を任意の MIDI ノートに設定できます。
- **設定の共有** — スタンドアロンと VST2 / VST3 が同じ設定ファイル（`%APPDATA%\PhysPiano\settings.ini` と、保存ごとの `<名前>.ini`）を読み書きします。

## 同梱ツール

| 実行ファイル | 内容 |
| --- | --- |
| `physpiano_synth.exe` | スタンドアロン音源。画面上の鍵盤、PC キーボード、MIDI IN から演奏できます。 |
| `physpiano_gui.exe` | MIDI ファイルを WAV / MP3 に変換する GUI。 |
| `physpiano_cli.exe` | 同じ変換をコマンドラインで行うツール。 |
| `PhysPianoVST2.dll` | VST 2.4 インストゥルメント。 |
| `PhysPianoVST3.vst3` | VST 3 インストゥルメント（Steinberg SDK を使用）。 |

### MIDI → WAV / MP3 変換

![PhysPiano MIDI レンダラー](physPianoConverterUI.png)

*オフライン変換ツール `physpiano_gui`*

MIDI ファイルを選び、フォーマット・サンプルレート・チャンネル数・ビット深度（または MP3 ビットレート）を指定して書き出します。
音色やエンジン、リバーブの種類、チューニング、ブライトネス、響板、共鳴などを画面から変更でき、入力ファイルはウィンドウへのドラッグ＆ドロップでも受け付けます。
ファイルパスは内部で UTF-8 からワイド文字に変換するため、日本語を含むパスでも扱えます。

### スタンドアロン音源

- ノブは縦ドラッグ、ホイール（Shift / Ctrl で微調整）、ダブルクリックでリセット。ノブ下の数値をクリックすると直接入力できます。
- 画面鍵盤はクリック位置の高さでベロシティが決まります。PC キーボードは Z〜M 行と Q〜P 行、オクターブは矢印キー。
- MIDI IN ボタンで入力デバイスを切り替えます。デバイスの抜き差しは別スレッドで監視し、再接続時は自動で開き直します。
- ステレオレベルメーター（ピークホールド付き）、発音数、オーディオスレッド負荷、同時発音数の選択を表示します。
- パネルは **VOICE / DYNAMICS / BODY / SYSTEM** の 4 つのタブに分かれ、表示されるノブは一度に 1 行分だけです。
  - **VOICE** — ソフト（SOFT HAMMER）とハード（HARD HAMMER）のハンマー硬さ、ブライトネス、インハーモニシティ、HAMMER NOISE ボタン。2 つの硬さはベロシティに応じて補間されます。
  - **DYNAMICS** — エンベロープ（ATTACK / DECAY / RELEASE / STRIKE）、DAMPING ボタン、RELEASE BLOOM（MUTE / NATURAL / BLOOM）、5 点のベロシティカーブ（0 / 25 / 50 / 75 / 100 % の入力位置をドラッグ）。
  - **BODY** — 響板（SOUNDBOARD）、共鳴（RESONANCE）、リバーブ量、WIDTH、チューニング（TUNING）、中心音（CENTER）、`.scl` ファイルの読み込みと EQ TEMP への戻し。リバーブタイプは Hall / Studio / Bath / Room の 4 つ。
  - **SYSTEM** — 音量、同時発音数、SETTINGS NAME と設定の Save / Load / Delete / Reset。
- 押している鍵には、鳴らしたベロシティをオレンジの線で表示します（鍵の上端が最弱、下端が最強）。黒鍵は短いため、線の範囲も黒鍵の長さに合わせてあります。

### 設定の保存と共有

SYSTEM タブの **Save** は現在の全パラメータと SETTINGS NAME を、**Load** は保存済みの設定を読み込みます（ドロップダウンから選択）。**Delete** は設定ファイルを削除し、**Reset** は既定値に戻します（保存は次の Save 時）。名前が `Default` のときは共有の `settings.ini` に、それ以外の名前は同じフォルダの `<名前>.ini` に保存され、読み込んだ名前はステータス行に表示されます。

## 動作環境と配布物

Windows 10 / 11（64 bit）。MP3 出力は Media Foundation を使用します。VST2 / VST3 プラグインは各ホストのプラグインフォルダに配置して使用します。

ソースコードは非公開のため、ビルド手順は公開していません。配布物は次のとおりです。

```
physpiano_synth.exe     スタンドアロン音源
physpiano_gui.exe       MIDI レンダラー（GUI）
physpiano_cli.exe       コマンドライン版
PhysPianoVST2.dll       VST 2.4 インストゥルメント
PhysPianoVST3.vst3      VST 3 インストゥルメント
libphyspiano.dll        C API の共有ライブラリ
```

## 使い方（CLI）

```powershell
# MIDI → 24 bit WAV（既定設定）
.\physpiano_cli.exe render song.mid -o song.wav

# MIDI → MP3
.\physpiano_cli.exe render song.mid -o song.mp3 --mp3-bitrate 192

.\physpiano_cli.exe --help
```

`--preset` で音色、`--engine 0` で導波管エンジン、`--reverb-type` で Hall / Studio / Bath / Room を選べます。音色まわりでは `--soft-hardness` / `--hard-hardness`（ソフト・ハード時のハンマー硬さ）、`--velocity-curve`（0 / 25 / 50 / 75 / 100 % の出力ベロシティを 5 つ並べる）、`--attack` / `--decay` / `--release` / `--strike`（エンベロープ）、`--release-bloom`、`--scala` と `--center-note`（Scala 音律）を指定できます。

設定は既定で共有ファイル（`settings.ini`）から読み込まれ、`--no-settings` で無視、`--settings <file>` で別ファイルを読み込み、`--save-settings [file]` で書き出せます。個別のオプションは読み込んだ値より優先されます。オプションの一覧は `--help` で確認できます。

## C API（`include/physpiano.h`）

公開 API は C のヘッダー 1 枚（`physpiano.h`）で、C と C++ の両方から使えます。共有ライブラリ `libphyspiano.dll` のインポートライブラリに、`PHYSPIANO_BUILD_DLL` を定義せずにリンクします。バージョンは `PHYSPIANO_VERSION_STRING`（0.5.0）で確認できます。

### リアルタイム

```c
#include <physpiano.h>

pp_config config;
pp_config_init(&config);
config.sample_rate = 48000.0;
config.max_voices = 32;
config.reverb_type = PP_REVERB_HALL;  /* Hall / Studio / Bath / Room */

pp_context* piano = pp_create(&config);
if (!piano) {
    /* pp_last_error() に理由が入ります */
}

pp_event on = {0};
on.type = PP_EVENT_NOTE_ON;
on.note = 60;        /* 中央の C */
on.velocity = 0.8f;  /* 0..1 */
pp_send_event(piano, &on);

float block[512 * 2];
pp_render(piano, block, 512, 2);

pp_event off = {0};
off.type = PP_EVENT_NOTE_OFF;
off.note = 60;
pp_send_event(piano, &off);

pp_destroy(piano);
```

`pp_render()` はメモリを確保せず、出力はインターリーブされた float です（1 または 2 チャンネル）。鳴らしたいブロックの直前にイベントを送ります。

### オフライン

```c
pp_render_midi_to_file("input.mid", "output.wav", NULL, NULL);

pp_render_events_to_file(events, 4, 0.0, "out.mp3", &config, &options);
```

`config` と `options` に `NULL` を渡すと既定値になります。出力形式は拡張子で決まり（`.wav` / `.mp3`）、`duration_seconds <= 0` のときは最後のイベント + `tail_seconds` までレンダリングします。

### 主な関数

| 関数 | 内容 |
| --- | --- |
| `pp_create()` / `pp_destroy()` | コンテキストの生成と破棄（`NULL` で既定設定） |
| `pp_send_event()` | ノート、ペダル、リセットなどのイベント送信 |
| `pp_render()` | float ブロックのレンダリング |
| `pp_set_config()` | 再生中のパラメータ更新（モーダルエンジンのみ） |
| `pp_get_stats()` | 発音数、同時発音の上限、待機イベント数、CPU 負荷の取得 |
| `pp_render_midi_to_file()` | MIDI ファイル → WAV / MP3 |
| `pp_render_events_to_file()` | イベント列 → WAV / MP3 |
| `pp_preset_*()` / `pp_reverb_type_*()` | プリセットとリバーブ種別の列挙・検索 |
| `pp_config_save_file()` / `pp_config_load_file()` / `pp_config_delete_file()` | 設定ファイルの保存・読み込み・削除 |
| `pp_config_default_path()` | 共有設定ファイルのパス（`%APPDATA%\PhysPiano\settings.ini`） |
| `pp_settings_preset_path()` / `pp_settings_preset_count()` / `pp_settings_preset_name()` | 名前付き設定のパス取得と、保存済み設定の列挙 |
| `pp_config_load_scala()` | Scala `.scl` の読み込みと `tuning_*` フィールドへの反映 |

### 設定と音律

```c
pp_config_save_file(&config, pp_config_default_path());
pp_config_load_file(&config, pp_config_default_path());
pp_config_delete_file(pp_config_default_path());
pp_config_load_scala(&config, "my_scale.scl", 60);  /* 中心音 = 中央の C */

/* 共有ファイルの隣に置かれる、名前付きの設定。 */
const char* path = pp_settings_preset_path("Grand Piano"); /* 使えない名前なら NULL */
pp_config_save_file(&config, path);
for (int i = 0; i < pp_settings_preset_count(); ++i)
    puts(pp_settings_preset_name(i)); /* 保存済みの設定名（名前順） */
```

`pp_config_load_scala()` は `tuning_scale_*` を埋め、`tuning_center_note` も設定します（中心音に `-1` を渡すと現在の値を維持）。スケールのルートは中心音の `tuning_hz` における平均律の周波数で、各 MIDI ノートはスケールの度数に従って配置されます。

### スレッドと設定

コンテキストはスレッドセーフではありません（1 つのコンテキストを同時に 1 スレッドから使います）。例外として `pp_set_config()` は `pp_render()` の実行中に別スレッドから呼べます。ただしプリセットの変更は響板の再合成を呼び出し側のスレッドで行うため数百ミリ秒かかります。オーディオスレッドからは呼ばないでください。

`pp_config` と `pp_file_options` は `struct_size` を持つため、古いヘッダーでビルドしたプログラムでも、末尾に追加されたフィールドが既定値のまま動作します。

## DIP-Bench での計測

![DIP-Bench の計測画面](dipBenchResult.png)

Digital Piano Benchmark（DIP-Bench 0.05）で、仮想 MIDI ポートと仮想オーディオケーブル経由で入出力をつないで計測したときの記録です。

| 項目 | 値 |
| --- | --- |
| ベロシティごとの波形 | 112 / 112（100.00%） |
| 鍵盤ごとの波形 | 88 / 88（100.00%） |
| 音量の Spearman 相関 | 0.998770 |
| 鍵盤間の音量ばらつき（標準偏差） | 3.11 dB |
| 計測レイテンシ | 平均 148.8 ms、標準偏差 7.0 ms |

レイテンシの値には仮想デバイスの往復が含まれるため、プラグインやスタンドアロン音源単体の遅延を表すものではありません。
この計測は 1 つの環境での結果であり、音色の優劣を保証するものではありません。

## 制限事項

- ピッチベンドは現在反映していません。
- ダンパーはオン／オフの切り替えベースで、ハーフペダルや踏み直しの細かい挙動はモデル化していません。
- SMPTE のタイムディビジョンと MIDI フォーマット 2 には対応していません。
- MP3 出力は Windows のみ（Media Foundation）。
- WAV 出力は 4 GB 未満のファイルに限られます。
- サンプル音源の読み込みや外部音源ライブラリの使用はできません。音はすべて計算で生成します。

## ライセンス

© 2026 FLiK / FRSK1214. `LICENSE` に従います。商用利用は可能ですが、ソフトウェア自体の再配布と改変は認めていません（書き出したオーディオの権利は利用者にあります）。ソースコードは非公開です。

---

# PhysPiano (English)

A physically modeled acoustic piano written in C++17. It does not load samples; the sound is synthesized from string, hammer, damper and soundboard behavior. A C library, a standalone instrument, a MIDI-to-WAV/MP3 renderer and VST2/VST3 plugins share the same engine.

## Features

- **Two engines** — a modal engine (default) and a digital-waveguide engine. The modal engine adds two string polarizations, phantom partials, sympathetic resonance and a synthesized soundboard.
- **Hammer model** — a nonlinear hammer is integrated against the modes of the unison strings; velocity changes the contact time, the strike noise and the balance of upper partials.
- **String behavior** — stiffness dispersion (inharmonicity), slight unison detune, a per-note decay curve, dampers, sustain and sostenuto pedals.
- **Touch-dependent hammer** — separate soft (ppp) and hard (fff) hammer hardness, blended across the velocity range, plus an editable five-point velocity curve.
- **Envelope** — attack, decay, release and strike-noise amounts can be shaped.
- **Four-way round robin** — repeated notes cycle through four slightly different stiffness, tuning and noise seeds.
- **Peak limiter** — a stereo-linked look-ahead limiter keeps dense chords and high gain settings from clipping.
- **Four voicing presets** — Concert Grand, Bright Grand, Viennese Imperial and Vintage Upright. These are hand-tuned approximations of instrument character, not measurements.
- **Voice management** — 16 to 256 voices. Above the limit, or when the audio thread runs out of time, the quietest voices fade out first.
- **I/O** — a real-time C API (send events, render float blocks) and offline rendering of event lists or Standard MIDI Files. WAV output is 16/24-bit PCM or 32-bit float; MP3 output uses Media Foundation on Windows.
- **MIDI** — formats 0 and 1, tempo map, note on/off, CC64 (sustain), CC66 (sostenuto) and CC120/121/123. Pitch bend is accepted but currently ignored.
- **Tuning** — Scala `.scl` files, with a freely chosen tuning center note.
- **Shared settings** — the standalone and both plug-ins read and write the same settings files (`%APPDATA%\PhysPiano\settings.ini` plus one `<name>.ini` per saved setting).

## Tools

| Binary | Description |
| --- | --- |
| `physpiano_synth.exe` | Standalone instrument with an on-screen keyboard, computer keyboard and MIDI input. |
| `physpiano_gui.exe` | GUI that renders MIDI files to WAV or MP3. |
| `physpiano_cli.exe` | The same rendering from the command line. |
| `PhysPianoVST2.dll` | VST 2.4 instrument. |
| `PhysPianoVST3.vst3` | VST 3 instrument, built with the Steinberg SDK. |

![PhysPiano MIDI renderer](physPianoConverterUI.png)

*The offline renderer, `physpiano_gui`*

The renderer takes a MIDI file and an output format, sample rate, channel count and bit depth (or MP3 bitrate). Preset, engine, reverb type, tuning, brightness, soundboard and resonance can be changed in the window, and a MIDI file can be dropped onto it. Paths are converted from UTF-8 internally, so non-ASCII file names work.

### Instrument

The panel is split into four tabs, so only one row of knobs is shown at a time:

- **VOICE** — soft (SOFT HAMMER) and hard (HARD HAMMER) hammer hardness, brightness, inharmonicity and the HAMMER NOISE button. The two hardness values are blended across the velocity range.
- **DYNAMICS** — the envelope (ATTACK / DECAY / RELEASE / STRIKE), the DAMPING button, RELEASE BLOOM (MUTE / NATURAL / BLOOM) and the draggable five-point velocity curve (input at 0 / 25 / 50 / 75 / 100 %).
- **BODY** — soundboard, sympathetic resonance, reverb amount, width, tuning and the center note, plus `.scl` loading and a way back to equal temperament. Reverb types are Hall, Studio, Bath and Room.
- **SYSTEM** — volume, polyphony, the SETTINGS NAME field and the settings Save / Load / Delete / Reset buttons.

A held key shows the velocity that triggered it as an orange line: the top of the key is the softest touch and the bottom the hardest. Black keys are shorter, so their line has its own shorter span.

### Settings

**Save** writes every current control together with the SETTINGS NAME, **Load** reads a saved set back (chosen from a dropdown), **Delete** removes one, and **Reset** restores the defaults (the file is left alone until the next Save). The name decides the file: `Default` uses the shared `settings.ini`, any other name saves to `<name>.ini` in the same folder. The loaded name is shown in the status line, and the standalone and both plug-ins share the same files.

## Requirements and deliverables

Windows 10 / 11 (64-bit). MP3 output uses Media Foundation. The VST2 / VST3 plugins are installed into the plugin folder of the host.

The source code is not distributed and build instructions are not published. The deliverables are:

```
physpiano_synth.exe     standalone instrument
physpiano_gui.exe       MIDI renderer (GUI)
physpiano_cli.exe       command line renderer
PhysPianoVST2.dll       VST 2.4 instrument
PhysPianoVST3.vst3      VST 3 instrument
libphyspiano.dll        C API shared library
```

## CLI

```powershell
.\physpiano_cli.exe render song.mid -o song.wav
.\physpiano_cli.exe render song.mid -o song.mp3 --mp3-bitrate 192
.\physpiano_cli.exe --help
```

`--preset` selects a voicing, `--engine 0` selects the waveguide engine, and `--reverb-type` selects Hall, Studio, Bath or Room. Tone shaping is available through `--soft-hardness` / `--hard-hardness`, `--velocity-curve` (five output values at 0 / 25 / 50 / 75 / 100 % input), `--attack` / `--decay` / `--release` / `--strike`, `--release-bloom`, and `--scala` with `--center-note` for Scala tuning.

By default the render uses the shared settings file. `--no-settings` ignores it, `--settings <file>` loads another file, and `--save-settings [file]` writes the result back; individual options override loaded values. See `--help` for the full option list.

## C API (`include/physpiano.h`)

The public API is a single C header (`physpiano.h`) and works from both C and C++. Link the import library of `libphyspiano.dll` without defining `PHYSPIANO_BUILD_DLL` (that macro is only for building the library itself). `PHYSPIANO_VERSION_STRING` reports the version (0.5.0).

### Real-time

```c
#include <physpiano.h>

pp_config config;
pp_config_init(&config);
config.sample_rate = 48000.0;
config.max_voices = 32;
config.reverb_type = PP_REVERB_HALL;  /* Hall / Studio / Bath / Room */

pp_context* piano = pp_create(&config);
if (!piano) {
    /* pp_last_error() describes the failure */
}

pp_event on = {0};
on.type = PP_EVENT_NOTE_ON;
on.note = 60;        /* middle C */
on.velocity = 0.8f;  /* 0..1 */
pp_send_event(piano, &on);

float block[512 * 2];
pp_render(piano, block, 512, 2);

pp_event off = {0};
off.type = PP_EVENT_NOTE_OFF;
off.note = 60;
pp_send_event(piano, &off);

pp_destroy(piano);
```

`pp_render()` allocates no memory and writes interleaved floats (one or two channels). Send an event just before rendering the block in which it should sound.

### Offline

```c
pp_render_midi_to_file("input.mid", "output.wav", NULL, NULL);

pp_render_events_to_file(events, 4, 0.0, "out.mp3", &config, &options);
```

`NULL` config or options select the defaults. The container follows the file extension (`.wav` or `.mp3`), and `duration_seconds <= 0` renders until the last event plus `tail_seconds`.

### Functions

| Function | Purpose |
| --- | --- |
| `pp_create()` / `pp_destroy()` | Create and destroy a context (`NULL` uses the defaults) |
| `pp_send_event()` | Queue notes, pedals, resets |
| `pp_render()` | Render a float block |
| `pp_set_config()` | Update live parameters (modal engine only) |
| `pp_get_stats()` | Active voices, polyphony limit, pending events, CPU load |
| `pp_render_midi_to_file()` | MIDI file to WAV / MP3 |
| `pp_render_events_to_file()` | Event list to WAV / MP3 |
| `pp_preset_*()` / `pp_reverb_type_*()` | Enumerate and look up presets and reverb types |
| `pp_config_save_file()` / `pp_config_load_file()` / `pp_config_delete_file()` | Save, load and delete settings files |
| `pp_config_default_path()` | Path of the shared settings file (`%APPDATA%\PhysPiano\settings.ini`) |
| `pp_settings_preset_path()` / `pp_settings_preset_count()` / `pp_settings_preset_name()` | Path of a named setting and a list of the saved ones |
| `pp_config_load_scala()` | Read a Scala `.scl` file into the `tuning_*` fields |

### Settings and tuning

```c
pp_config_save_file(&config, pp_config_default_path());
pp_config_load_file(&config, pp_config_default_path());
pp_config_delete_file(pp_config_default_path());
pp_config_load_scala(&config, "my_scale.scl", 60);  /* root = middle C */

/* Named settings, kept next to the shared file. */
const char* path = pp_settings_preset_path("Grand Piano"); /* NULL if unusable */
pp_config_save_file(&config, path);
for (int i = 0; i < pp_settings_preset_count(); ++i)
    puts(pp_settings_preset_name(i)); /* the saved ones, sorted */
```

`pp_config_load_scala()` fills `tuning_scale_*` and sets `tuning_center_note` (pass `-1` as the center to keep the current note). The scale root is the center note's equal-tempered frequency for `tuning_hz`, and every MIDI note is then placed by the scale degrees.

### Threading and configuration

A context is not thread safe: use it from one thread at a time. As an exception, `pp_set_config()` may be called from another thread while `pp_render()` runs. A preset change re-synthesizes the soundboard on the calling thread and takes a few hundred milliseconds, so do not call it from the audio thread.

`pp_config` and `pp_file_options` carry `struct_size`, so programs built against an older header keep working: fields added at the end keep their defaults.

## DIP-Bench measurement

![DIP-Bench result](dipBenchResult.png)

Recorded with Digital Piano Benchmark (DIP-Bench 0.05), with input and output routed through a virtual MIDI port and a virtual audio cable.

| Item | Value |
| --- | --- |
| Waveforms per velocity | 112 / 112 (100.00%) |
| Waveforms per key | 88 / 88 (100.00%) |
| Volume Spearman correlation | 0.998770 |
| Volume spread across keys (std. dev.) | 3.11 dB |
| Measured latency | mean 148.8 ms, std. dev. 7.0 ms |

The latency figure includes the round trip through the virtual devices, so it does not represent the latency of the plugin or the standalone instrument alone. This is the result of one measurement environment, not a guarantee of sound quality.

## Limitations

- Pitch bend is accepted but not applied.
- The damper is on/off based; half-pedal and re-pedaling detail are not modeled.
- SMPTE time divisions and MIDI format 2 are not supported.
- MP3 output is Windows-only (Media Foundation).
- WAV output is limited to files below 4 GB.
- No sample loading or external instrument libraries; everything is synthesized.

## License

© 2026 FLiK / FRSK1214. See `LICENSE`. Commercial use is permitted; redistribution and modification of the software are not (rendered audio belongs to you). The source code is not distributed.
