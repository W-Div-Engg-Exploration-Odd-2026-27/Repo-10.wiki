## 2D Sheets

<img width="982" height="1337" alt="WhatsApp Image 2026-11-13 at 11 04 19 PM" src="https://github.com/user-attachments/assets/c603aa13-f2bb-4fc1-a4ee-bd9eaf94c8f5" />
<img width="925" height="1372" alt="WhatsApp Image 2026-11-13 at 11 05 38 PM" src="https://github.com/user-attachments/assets/f5cbb002-407b-468c-839d-1d68b906f9af" />
<img width="1080" height="1490" alt="WhatsApp Image 2026-11-13 at 11 05 42 PM" src="https://github.com/user-attachments/assets/b49bf67f-ce31-462e-90ae-973d40d7a353" />
<img width="1024" height="1471" alt="WhatsApp Image 2026-11-13 at 11 06 01 PM" src="https://github.com/user-attachments/assets/2bc4253a-018b-4e16-8d3d-89d216e66ce1" />
<img width="874" height="1530" alt="WhatsApp Image 2026-11-13 at 11 06 13 PM" src="https://github.com/user-attachments/assets/db1e9a75-acda-4417-8d2c-453c1d42e298" />
<img width="1600" height="1597" alt="WhatsApp Image 2026-11-13 at 11 06 26 PM" src="https://github.com/user-attachments/assets/3052a265-e16d-4082-b971-3b59937d8bea" />
<img width="1600" height="1186" alt="WhatsApp Image 2026-11-13 at 11 06 37 PM" src="https://github.com/user-attachments/assets/c51fc2b2-d15f-48ef-9438-10755ea474c9" />
<img width="1040" height="1600" alt="image" src="https://github.com/user-attachments/assets/2a71e58e-efad-4c14-91ab-c8c8e84e84dc" />


## 3D MODEL SHEETS 
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 17 47 PM" src="https://github.com/user-attachments/assets/19f6268e-8714-4508-8c87-1e4d3562e24d" />
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 18 53 PM" src="https://github.com/user-attachments/assets/c70d189d-425d-4ff4-8d48-e4074913616f" />
<img width="1600" height="767" alt="WhatsApp Image 2026-11-13 at 11 20 40 PM" src="https://github.com/user-attachments/assets/d7bf62ef-2016-472c-b378-48a67d545874" />
<img width="1600" height="764" alt="WhatsApp Image 2026-11-13 at 11 21 14 PM" src="https://github.com/user-attachments/assets/c9ae2b42-1a88-4c4f-b2b3-b5b6522a8c06" />
<img width="1600" height="768" alt="WhatsApp Image 2026-11-13 at 11 22 38 PM" src="https://github.com/user-attachments/assets/915d3dac-1c14-4299-9185-79f8abd5e8c8" />
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 24 18 PM" src="https://github.com/user-attachments/assets/29af2552-0dc3-48ed-a595-9f91e952b7d3" />
<img width="1600" height="764" alt="WhatsApp Image 2026-11-13 at 11 25 46 PM" src="https://github.com/user-attachments/assets/704c7da4-105f-412f-9a4c-26afa32b9cdd" />
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 26 18 PM" src="https://github.com/user-attachments/assets/9c4cd315-c756-4d20-b0ac-6137db56fc27" />
<img width="1600" height="764" alt="WhatsApp Image 2026-11-13 at 11 26 32 PM" src="https://github.com/user-attachments/assets/5fa40722-10c8-4410-8b1f-c70d5014c41e" />
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 26 45 PM" src="https://github.com/user-attachments/assets/bcea3482-6398-4567-af6c-8d9e65a84dbe" />
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 26 58 PM" src="https://github.com/user-attachments/assets/3666a121-5c93-4fb6-be40-055c58ef44ac" />
<img width="1600" height="765" alt="WhatsApp Image 2026-11-13 at 11 27 47 PM" src="https://github.com/user-attachments/assets/4c17ef25-5366-4247-81f7-c0a13e2a38d2" />
<img width="1600" height="872" alt="WhatsApp Image 2026-11-24 at 4 12 34 PM" src="https://github.com/user-attachments/assets/5a64904b-faf4-4c3e-875a-e818dd5a7d74" />
<img width="1572" height="824" alt="WhatsApp Image 2026-11-24 at 4 19 13 PM" src="https://github.com/user-attachments/assets/386e2cb0-0ba6-423d-bd58-9c91ecc04c12" />

<img width="760" height="415" alt="WhatsApp Image 2026-11-24 at 4 16 09 PM" src="https://github.com/user-attachments/assets/72059757-d4a0-4b6e-82eb-23b629072f6b" />




## FLOW CHART
```mermaid
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 70, "rankSpacing": 45}, "themeVariables": {"edgeLabelBackground": "#ffffff"}}}%%
flowchart TD
    A([Start]) --> B[Initialize ESP32, camera, sensor]
    B --> C[Start the feeder motor]
    C --> D[/Feed the grains to funnel/]
    D --> E[Grains move on the conveyor belt]
    E --> F{Camera detects the shape & colour?}
    F -- Yes --> G[/ESP32 receives the camera signal/]
    F -- No --> D
    G --> H[ESP32 identifies the grain type]
    H --> I{Type 1?}
    I -- Yes --> J[Servo rotates to Bin 1]
    I -- No --> K{Type 2?}
    K -- Yes --> L[Servo rotates to Bin 2]
    K -- No --> M{Type 3?}
    M -- Yes --> N[Servo rotates to Bin 3]
    M -- No --> O[Servo rotates to Bin 4]
    J --> P[Grain collected to bin]
    L --> P
    N --> P
    O --> P
    P --> Q{More grain?}
    Q -- No --> R([Stop])
    Q -- Yes --> D
```

## CIRCUIT DAIGRAM

<img width="788" height="604" alt="WhatsApp Image 2026-11-24 at 2 19 30 PM" src="https://github.com/user-attachments/assets/55789a61-b6c9-4ae5-a7e9-d3314ab57382" />


