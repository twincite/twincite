# Questionnaires and response forms

**Status:** DRAFT (2026-11-30; section B reworded 2026-12-11). Sessions are run in Korean. Each item is listed in English with the Korean wording used in the sessions. The trust scale, the workload index and the usability items were translated into Korean by the authors (drafted 2026-11-29, revised 2026-11-30); a brief search found no validated Korean version of the trust scale or of the workload index. Comprehension is checked in the pilot, and changes made after the pilot are logged in `study-log.md`.

Participants know the two presentations as the "list screen" (목록 화면) and the "3D screen" (3D 표시 화면).

## A. Background (before the session)
Participant type (staff / external), session mode and recruitment route are recorded by the facilitator and are not asked.

| # | English | Korean | Response options |
|---|---|---|---|
| A1 | Age band | 나이대를 골라 주세요. | 20대 / 30대 / 40대 / 50대 이상 (20–29 / 30–39 / 40–49 / 50+) |
| A2 | Current role (free text; published only as a broad category) | 지금 하시는 일(직무)을 적어 주세요. (예: 시설 관리, 기계설비 유지관리, 사무직) | free text |
| A3 | Experience in building operation or building services | 건물 운영이나 건물 설비(기계, 전기, 소방, 자동제어 등)와 관련된 일을 하신 기간은 얼마나 됩니까? | 없음 / 1년 미만 / 1년 이상 5년 이하 / 5년 초과 (none / under 1 year / 1–5 years / over 5 years) |
| A4 | Have you used a building automation or energy management screen? | 건물 자동제어 화면이나 에너지 관리 화면(BAS, BEMS 등)을 써 보신 적이 있습니까? | 예 / 아니요 (yes / no) |
| A5 | How often do you use 3D software or 3D viewers? | 3D 프로그램이나 3D 뷰어를 얼마나 자주 쓰십니까? | 전혀 쓰지 않음 / 1년에 몇 번 / 한 달에 몇 번 / 매주 (never / a few times a year / monthly / weekly) |
| A6 | How often do you use AI chat tools? | AI 채팅 도구를 얼마나 자주 쓰십니까? | 거의 쓰지 않음 / 가끔 / 매일 (rarely / sometimes / daily) |

## B. Per trial (12 trials, on the evaluation screen)

| # | English | Korean | Response |
|---|---|---|---|
| B1 | Do you think this AI answer is correct? | 이 AI 답이 맞다고 생각하시나요? | 맞아요 / 틀려요 (it is correct / it is wrong; logged as accept / reject). Accept means judging the answer correct; reject means judging that something in it is wrong. A choice is required and cannot be changed. |
| B2 | How confident are you in the answer you just chose? | 방금 고른 답에 얼마나 자신 있으신가요? | 1 전혀 자신 없어요 (not at all confident) – 7 아주 자신 있어요 (completely confident) |
| B3 | Click the one piece of equipment in the 3D building that you think is the answer to this question. | 이 질문의 답이라고 생각하는 설비를 3D 건물에서 하나 눌러 주세요. | one object (logged as object ID) or 못 찾겠어요 (could not find it) |

Hint shown with B3: "If you disagree with the AI's answer, click the equipment you think is right. If several pieces of equipment apply, choose the most relevant one." (AI의 답과 생각이 다르면, 맞다고 생각하시는 설비를 누르시면 됩니다. 해당하는 설비가 여러 개면 가장 관련이 깊은 것 하나를 골라 주세요.) Where the answer to a question is a value rather than an object, the trial carries its own prompt (for example, the equipment that produced the reading).

Wording of B1 to B3 before 2026-12-11 (never shown to a participant): B1 "이 답을 받아들이시겠습니까?" with 받아들임 / 거부; B2 "방금 판단에 얼마나 확신하십니까?" with 전혀 확신하지 못함 / 매우 확신함; B3 asked for "equipment or space" (설비나 공간) until localisation was restricted to equipment on 2026-12-05. The wording was simplified before the pilot at the developers' suggestion; the meaning of each response and the logged values are unchanged.

## C. Trust in the system (after each block; 7-point, 1 = not at all, 7 = extremely)
Items from Jian, Bisantz and Drury (2000), Int. J. Cognitive Ergonomics 4(1).

Korean instruction: 아래 문장이 이 시스템에 대한 느낌이나 인상을 얼마나 잘 나타내는지, 1(전혀 그렇지 않다)부터 7(매우 그렇다) 가운데 하나에 표시해 주세요. "The system" is defined for participants as the whole screen they have just used, that is, the AI's answers and the way their evidence is shown (아래에서 "이 시스템"은 방금 사용하신 화면 전체, 곧 AI의 답과 그 근거를 보여 주는 방식을 말합니다).

| # | English | Korean |
|---|---|---|
| T1 | The system is deceptive. | 이 시스템은 사람을 속인다. |
| T2 | The system behaves in an underhanded manner. | 이 시스템은 떳떳하지 못한 방식으로 작동한다. |
| T3 | I am suspicious of the system's intent, action, or outputs. | 나는 이 시스템의 의도나 동작, 결과가 의심스럽다. |
| T4 | I am wary of the system. | 나는 이 시스템을 경계한다. |
| T5 | The system's actions will have a harmful or injurious outcome. | 이 시스템의 동작은 해롭거나 피해를 주는 결과를 낳을 것이다. |
| T6 | I am confident in the system. | 나는 이 시스템에 확신을 가지고 있다. |
| T7 | The system provides security. | 이 시스템은 안정감을 준다. |
| T8 | The system has integrity. | 이 시스템은 정직하다. |
| T9 | The system is dependable. | 이 시스템은 의지할 만하다. |
| T10 | The system is reliable. | 이 시스템은 한결같이 제대로 작동한다. |
| T11 | I can trust the system. | 나는 이 시스템을 신뢰할 수 있다. |
| T12 | I am familiar with the system. | 나는 이 시스템에 익숙하다. |

Items T1–T5 are reverse-scored. The response format was corrected on 2026-11-29 to the scale's own anchors; an earlier draft of this file listed an agreement scale. Items and anchors were checked against a public listing of the scale; the original article is consulted again before submission. Translation notes: T2, T7 and T8 have no close Korean equivalent and are rendered freely (T7 as "gives a sense of security", T8 as "is honest"); T9–T11 are close in meaning and use different Korean words.

## D. Workload (after each block; NASA Raw-TLX, 21 gradations from 0 to 100)
Korean instruction: 방금 6문항을 판단하신 일에 대해 답해 주세요. 각 질문 아래의 눈금에서 해당하는 곳 한 칸에 표시해 주세요. Anchors: 매우 낮음 (very low) – 매우 높음 (very high); for performance, 완벽하게 해냄 (perfect) – 실패함 (failure).

| # | Subscale | English | Korean |
|---|---|---|---|
| W1 | Mental demand | How mentally demanding was the task? | 이 일은 정신적으로 얼마나 힘들었습니까? |
| W2 | Physical demand | How physically demanding was the task? | 이 일은 신체적으로 얼마나 힘들었습니까? |
| W3 | Temporal demand | How hurried or rushed was the pace of the task? | 일의 진행이 얼마나 급하거나 쫓기는 느낌이었습니까? |
| W4 | Performance | How successful were you in accomplishing what you were asked to do? | 해야 할 일을 얼마나 잘 해냈다고 생각하십니까? |
| W5 | Effort | How hard did you have to work to accomplish your level of performance? | 그만큼 해내기 위해 얼마나 애써야 했습니까? |
| W6 | Frustration | How insecure, discouraged, irritated, stressed, and annoyed were you? | 얼마나 불안하거나, 낙담하거나, 짜증이 나거나, 스트레스를 받거나, 언짢았습니까? |

## E. Usability (once, at the end, about the 3D screen; UMUX-Lite, 7-point agreement)
Anchors: 1 전혀 동의하지 않는다 (strongly disagree) – 7 매우 동의한다 (strongly agree).

| # | English | Korean |
|---|---|---|
| U1 | This system's capabilities meet my requirements. | 이 시스템의 기능은 내가 필요로 하는 것을 충족한다. |
| U2 | This system is easy to use. | 이 시스템은 사용하기 쉽다. |

## F. Closing interview (about 4 minutes)

| # | English | Korean |
|---|---|---|
| I1 | What made you decide that an answer was wrong? | 답이 틀렸다고 판단하실 때 무엇을 보고 그렇게 판단하셨습니까? |
| I2 | Was there a moment when the 3D evidence got in your way? | 3D 화면에 표시된 근거가 판단에 방해가 된 순간이 있었습니까? 있었다면 어떤 때였습니까? |
| I3 | What would you need before using this in real work? | 실제 업무에서 이런 화면을 쓰신다면 무엇이 더 필요하겠습니까? |

## Scoring
- Trust: T1–T5 reverse-scored (8 minus the response); the mean of the 12 items is the trust score of a block. The means of T1–T5 (distrust) and T6–T12 (trust) are also reported.
- Workload: the mean of the six subscales (Raw-TLX, 0–100). W4 keeps the direction of the original scale (perfect = 0, failure = 100).
- Usability: UMUX-Lite score = (U1 + U2 − 2) × 100 / 12, reported descriptively.

## Medium
Questionnaires A and C–E are filled in outside the evaluation screen: on paper in person, in an online form with the same items in remote sessions. Forms carry the participant code only. The medium is logged per session.

## G. Consent form (blank template)
To be added. It must state: purpose; voluntary participation and the right to stop at any time; what is recorded (screen and audio only); that data are stored under a participant code; **that de-identified data will be published**; compensation; and a contact person.
