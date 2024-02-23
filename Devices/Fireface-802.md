# Fireface 802

## Registers

### Inputs

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 0000     | AN 1 mute                  | 0=off 1=on                                 |
| 0001     | AN 1 fx send               | 1/10 fixed point, -65.0dB-0.0dB            |
| 0002     | AN 1 stereo                | 0=off 1=on                                 |
| 0003     | AN 1 record                | 0=off 1=on                                 |
| 0004     | AN 1 play channel          |                                            |
| 0005     | AN 1 msproc                | 0=off 1=on                                 |
| 0006     | AN 1 phase invert          | 0=off 1=on                                 |
| 0007     | AN 1 gain                  | 1/10 fixed point, 0.0dB-12.0dB             |
| 0008     | AN 1 level                 | 0=+4dBu 1=Lo Gain                          |
| 0020     | AN 1 low cut enabled       | 0=off 1=on                                 |
| 0021     | AN 1 low cut freq          | 20Hz-500Hz                                 |
| 0022     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |
| 0040     | AN 1 eq enabled            | 0=off 1=on                                 |
| 0041     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf                         |
| 0042     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 0043     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |
| 0044     | AN 1 eq band 1 q           | 1/10 fixed point                           |
| 0045     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 0046     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |
| 0047     | AN 1 eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |
| 0048     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |
| 0049     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 004A     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |
| 004B     | AN 1 eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |
| 0060     | AN 1 dynamics enabled      | 0=off 1=on                                 |
| 0061     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |
| 0062     | AN 1 dynamics attack       | 0-200                                      |
| 0063     | AN 1 dynamics release      | 100-999                                    |
| 0064     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |
| 0065     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |
| 0066     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |
| 0067     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |
| 0080     | AN 1 autolevel enabled     | 0=off 1=on                                 |
| 0081     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |
| 0082     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |
| 0083     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |
| 0100     | AN 2 mute                  | 0=off 1=on                                 |
| ...      | ...                        | ...                                        |
| 0200     | AN 3                       |                                            |
| 0300     | AN 4                       |                                            |
| 0400     | AN 5                       |                                            |
| 0500     | AN 6                       |                                            |
| 0600     | AN 7                       |                                            |
| 0700     | AN 8                       |                                            |
| 0800     | Mic 9                      |                                            |
| 0808     | Mic 9 48v                  | 0=off 1=on                                 |
| 0809     | Mic 9 hi-z                 | 0=off 1=on                                 |
| 0900     | Mic 10                     |                                            |
| 0A00     | Mic 11                     |                                            |
| 0B00     | Mic 12                     |                                            |
| 0C00     | AES L                      |                                            |
| 0D00     | AES R                      |                                            |
| 0E00     | ADAT 1                     |                                            |
| 0F00     | ADAT 2                     |                                            |
| 1000     | ADAT 3                     |                                            |
| 1100     | ADAT 4                     |                                            |
| 1200     | ADAT 5                     |                                            |
| 1300     | ADAT 6                     |                                            |
| 1400     | ADAT 7                     |                                            |
| 1500     | ADAT 8                     |                                            |
| 1600     | ADAT 9                     |                                            |
| 1700     | ADAT 10                    |                                            |
| 1800     | ADAT 11                    |                                            |
| 1900     | ADAT 12                    |                                            |
| 1A00     | ADAT 13                    |                                            |
| 1B00     | ADAT 14                    |                                            |
| 1C00     | ADAT 15                    |                                            |
| 1D00     | ADAT 16                    |                                            |

### Outputs

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 1E00     | AN 1 volume                | 1/10 fixed point, -65.0dB-6.0dB            |
| 1E01     | AN 1 balance               | -100-100                                   |
| 1E02     | AN 1 mute                  | 0=off 1=on                                 |
| 1E03     | AN 1 fx return             | 1/10 fixed point, -65.0dB-0.0dB            |
| 1E04     | AN 1 stereo                | 0=off 1=on                                 |
| 1E05     | AN 1 record                | 0=off 1=on                                 |
| 1E06     | AN 1 play channel          |                                            |
| 1E07     | AN 1 phase invert          | 0=off 1=invert                             |
| 1E08     | AN 1 level                 | 0=-10dBV, 1=+4dBu, 2=Hi Gain               |
| 1E20     | AN 1 low cut enabled       | 0=off 1=on                                 |
| 1E21     | AN 1 low cut freq          | 20Hz-500Hz                                 |
| 1E22     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |
| 1E40     | AN 1 eq enabled            | 0=off 1=on                                 |
| 1E41     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf                         |
| 1E42     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 1E43     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |
| 1E44     | AN 1 eq band 1 q           | 1/10 fixed point                           |
| 1E45     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 1E46     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |
| 1E47     | AN 1 eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |
| 1E48     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |
| 1E49     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 1E4A     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |
| 1E4B     | AN 1 eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |
| 1E60     | AN 1 dynamics enabled      | 0=off 1=on                                 |
| 1E61     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |
| 1E62     | AN 1 dynamics attack       | 0-200                                      |
| 1E63     | AN 1 dynamics release      | 100-999                                    |
| 1E64     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |
| 1E65     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |
| 1E66     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |
| 1E67     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |
| 1E80     | AN 1 autolevel enabled     | 0=off 1=on                                 |
| 1E81     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |
| 1E82     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |
| 1E83     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |
| 1EA0-1EB7 | AN 1 ?                    |                                            |
| 1EC0-1EC3 | AN 1 ?                    |                                            |
| 1EE0-1EFF | AN 1 ?                    |                                            |
| 1F00     | AN 2 volume                | 1/10 fixed point, -65.0-6.0                |
| ...      | ...                        | ...                                        |
| 2000     | AN 3                       |                                            |
| 2100     | AN 4                       |                                            |
| 2200     | AN 5                       |                                            |
| 2300     | AN 6                       |                                            |
| 2400     | AN 7                       |                                            |
| 2500     | AN 8                       |                                            |
| 2600     | PH 9                       |                                            |
| 2700     | PH 10                      |                                            |
| 2800     | PH 11                      |                                            |
| 2900     | PH 12                      |                                            |
| 2A00     | AES L                      |                                            |
| 2B00     | AES R                      |                                            |
| 2C00     | ADAT 1                     |                                            |
| 2D00     | ADAT 2                     |                                            |
| 2E00     | ADAT 3                     |                                            |
| 2F00     | ADAT 4                     |                                            |
| 3000     | ADAT 5                     |                                            |
| 3100     | ADAT 6                     |                                            |
| 3200     | ADAT 7                     |                                            |
| 3300     | ADAT 8                     |                                            |
| 3400     | ADAT 9                     |                                            |
| 3500     | ADAT 10                    |                                            |
| 3600     | ADAT 11                    |                                            |
| 3700     | ADAT 12                    |                                            |
| 3800     | ADAT 13                    |                                            |
| 3900     | ADAT 14                    |                                            |
| 3A00     | ADAT 15                    |                                            |
| 3B00     | ADAT 16                    |                                            |

### Reverb

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 3C00     | reverb enabled             | 0=off 1=on                                 |
| 3C01     | reverb type                | 0=Room 1 1=Room 2 2=Room 3 3=Room 4 4=Envelope 5=Gated 6=Classic |
| 3C02     | reverb predelay            | 0-999                                      |
| 3C03     | reverb low cut             | 20Hz-500Hz                                 |
| 3C04     | reverb room scale          | 1/100 fixed point, 0.50-2.00 (room 1-4 only) |
| 3C05     | reverb attack              | 5-400 (envelope only)                      |
| 3C06     | reverb hold                | 5-400 (envelope, gated only)               |
| 3C07     | reverb release             | 5-500 (envelope, gated only)               |
| 3C08     | reverb high cut            | 2000Hz-20000Hz                             |
| 3C09     | reverb time                | 1/10 fixed point 0.1-4.9 (classic only)    |
| 3C0A     | reverb high damp           | 2000Hz-20000Hz (classic only)              |
| 3C0B     | reverb smooth              | 0-100                                      |
| 3C0C     | reverb volume              | 1/10 fixed point, -65.0dB-0.0dB            |
| 3C0D     | reverb width               | 1/100 fixed point, 0.00-1.00               |

### Echo

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 3C20     | echo enabled               | 0=off 1=on                                 |
| 3C21     | echo type                  | 0=Stereo Echo 1=Stereo Cross 2=Pong Echo   |
| 3C22     | echo delay time            | 1/100 fixed point, 0.00-2.00               |
| 3C23     | echo feedback              | 0-100                                      |
| 3C24     | echo high cut              | 0=off 1=16k 2=12k 3=8k 4=4k 5=2k           |
| 3C25     | echo volume                | 1/10 fixed point, -65.0dB-0.0dB            |
| 3C26     | echo width                 | 1/100 fixed point, 0.00-1.00               |

### Control Room

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 3D00     | main out                   | 0=AN 1/2 1=AN 3/4 ... 8=ADAT 3/4           |
| 3D01     | mute enable                | 0=off 1=on                                 |
| 3D02     | main out dim               | 1/10 fixed point, -65.0dB-0.0dB            |
| 3D03     | dim                        | 0=off 1=on                                 |
| 3D04     | recall volume              | 1/10 fixed point, -65.0dB-0.0dB            |

### Clock

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 3D20     | clock source               | 0=Internal 1=Word Clock 2=AES 3=ADAT 1 4=ADAT 2 |
| 3D21     | sample rate                |                                            |
| 3D22     | word clock single speed    | 0=off 1=on                                 |
| 3D23     | word clock term            | 0=off 1=on                                 |

### Hardware

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 3D40     | optical in 1               | 0=ADAT 2 1=SPDIF                           |
| 3D41     | optical out 2              | 0=ADAT 2 1=SPDIF                           |
| 3D42     | AES channel status         | 0=Consumer 1=Professional                  |
| 3D43     | standalone MIDI            |                                            |
| 3D44     | CC-mode                    | 0=off 1=on                                 |
| 3D45     | standalone ARC             |                                            |
| 3D46     | optical out 1              | 0=ADAT 1=SPDIF                             |
| 3F97     | store state                | 0910=slot 1 0911=slot 2 0912=slot 3 0913=slot 4 0914=slot 5 0915=slot 6 |
| 3F99     | dump registers             | 0812                                       |

### Mixer

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 4000     | AN 1 -> AN 1               |                                            |
| 4001     | AN 2 -> AN 1               |                                            |
| 4002     | AN 3 -> AN 1               |                                            |
| 4003     | AN 4 -> AN 1               |                                            |
| 4004     | AN 5 -> AN 1               |                                            |
| 4005     | AN 6 -> AN 1               |                                            |
| 4006     | AN 7 -> AN 1               |                                            |
| 4007     | AN 8 -> AN 1               |                                            |
| 4008     | Mic 9 -> AN 1              |                                            |
| 4009     | Mic 10 -> AN 1             |                                            |
| 400A     | Mic 11 -> AN 1             |                                            |
| 400B     | Mic 12 -> AN 1             |                                            |
| 400C     | AES L -> AN 1              |                                            |
| 400D     | AES R -> AN 1              |                                            |
| 400E     | ADAT 1 -> AN 1             |                                            |
| 400F     | ADAT 2 -> AN 1             |                                            |
| 4010     | ADAT 3 -> AN 1             |                                            |
| 4011     | ADAT 4 -> AN 1             |                                            |
| 4012     | ADAT 5 -> AN 1             |                                            |
| 4013     | ADAT 6 -> AN 1             |                                            |
| 4014     | ADAT 7 -> AN 1             |                                            |
| 4015     | ADAT 8 -> AN 1             |                                            |
| 4016     | ADAT 9 -> AN 1             |                                            |
| 4017     | ADAT 10 -> AN 1            |                                            |
| 4018     | ADAT 11 -> AN 1            |                                            |
| 4019     | ADAT 12 -> AN 1            |                                            |
| 401A     | ADAT 13 -> AN 1            |                                            |
| 401B     | ADAT 14 -> AN 1            |                                            |
| 401C     | ADAT 15 -> AN 1            |                                            |
| 401D     | ADAT 16 -> AN 1            |                                            |
| 4040     | AN 1 -> AN 2               |                                            |
| 4080     | AN 1 -> AN 3               |                                            |
| 40C0     | AN 1 -> AN 4               |                                            |
| 4100     | AN 1 -> AN 5               |                                            |
| 4140     | AN 1 -> AN 6               |                                            |
| 4180     | AN 1 -> AN 7               |                                            |
| 41C0     | AN 1 -> AN 8               |                                            |
| 4200     | AN 1 -> PH 9               |                                            |
| 4240     | AN 1 -> PH 10              |                                            |
| 4280     | AN 1 -> PH 11              |                                            |
| 42C0     | AN 1 -> AES L              |                                            |
| 4300     | AN 1 -> AES R              |                                            |
| 4340     | AN 1 -> ADAT 1             |                                            |
| 4380     | AN 1 -> ADAT 2             |                                            |
| 43C0     | AN 1 -> ADAT 3             |                                            |
| 4400     | AN 1 -> ADAT 4             |                                            |
| 4440     | AN 1 -> ADAT 5             |                                            |
| 4480     | AN 1 -> ADAT 6             |                                            |
| 44C0     | AN 1 -> ADAT 7             |                                            |
| 4500     | AN 1 -> ADAT 8             |                                            |
| 4540     | AN 1 -> ADAT 9             |                                            |
| 4580     | AN 1 -> ADAT 1             |                                            |
| 45C0     | AN 1 -> ADAT 10            |                                            |
| 4600     | AN 1 -> ADAT 11            |                                            |
| 4640     | AN 1 -> ADAT 12            |                                            |
| 4680     | AN 1 -> ADAT 13            |                                            |
| 46C0     | AN 1 -> ADAT 14            |                                            |
| 4700     | AN 1 -> ADAT 15            |                                            |
| 4740     | AN 1 -> ADAT 16            |                                            |
