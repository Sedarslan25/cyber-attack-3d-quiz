# Cyber Attack · 3B Bilgi Oyunu

**Unity ve C# ile geliştirilen, siber güvenlik sorularını üç boyutlu bir laboratuvardaki görevlere dönüştüren Türkçe oyun.**

Oyuncu bir siber saldırı senaryosunda görev bilgisini alır, laboratuvarda ilerler ve karşısına çıkan çoktan seçmeli soruları yanıtlar.

## Oynanış videosu

https://github.com/user-attachments/assets/550f7b64-d144-4d29-8c75-a340f49bfd10

[Orijinal kaydı indir](https://github.com/Sedarslan25/cyber-attack-3d-quiz/releases/download/v1.0.0-demo/cyber-attack-3d-quiz-demo.mp4)

## Ekran görüntüleri

| Başlangıç | Görev bilgisi |
| --- | --- |
| ![Başlangıç](docs/screenshots/start-screen.png) | ![Görev](docs/screenshots/mission-briefing.png) |

![Oyun içi soru](docs/screenshots/quiz-gameplay.png)

## Örnek kullanım

Başlangıç ekranından görev metnine geçin. Soruları yanıtladıkça ilerleme göstergesini takip edin. Proje kamera yönetimi için Cinemachine, girdi işlemleri için Unity Input System kullanır.

## Çalıştırma

Unity Hub üzerinden proje kökünü Unity 6000.3.9f1 ile açın. Paketler ve önbellek hazır olduğunda Play düğmesine basın.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Highlights

- Narrative-driven cyber-security scenario and mission briefing flow
- 3D sci-fi environment with in-game UI
- Multiple-choice quiz interactions and progress tracking
- Turkish player-facing interface

## Built With

- Unity `6000.3.9f1` (Unity 6.3 LTS)
- Universal Render Pipeline (URP)
- Unity Input System and Cinemachine

## Run Locally

1. Install Unity Hub and Unity `6000.3.9f1`.
2. Clone this repository.
3. Open the repository root from Unity Hub.
4. Let Unity regenerate the `Library` cache, then press **Play**.

## Verification

The project was opened and played successfully in Unity `6000.3.9f1` on Windows in September 2026.

## Repository Notes

Unity-generated cache folders such as `Library`, `Temp`, and `Logs` are intentionally excluded. The source project, assets, packages, and project settings are versioned.

</details>
