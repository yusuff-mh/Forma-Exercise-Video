# Forma – Exercise Video Generation

This repository is dedicated to generating AI-powered exercise demonstration videos for the **Forma Fitness App**.

Each team member is responsible for one group of exercises. The goal is to generate consistent, realistic, and high-quality videos that demonstrate the correct execution of each exercise.

## Exercise Groups

### Group 1
| # | Exercise ID | Exercise Name |
|---|---|---|
| 1 | `bench_press` | Barbell Bench Press |
| 2 | `incline_db_press` | Incline Dumbbell Press |
| 3 | `db_bench` | Dumbbell Bench Press |
| 4 | `machine_chest_press` | Machine Chest Press |
| 5 | `cable_fly` | Cable Fly |
| 6 | `push_up` | Push-ups |
| 7 | `pull_up` | Pull-ups |

### Group 2
| # | Exercise ID | Exercise Name |
|---|---|---|
| 1 | `barbell_row` | Barbell Row |
| 2 | `lat_pulldown` | Lat Pulldown |
| 3 | `seated_row` | Seated Cable Row |
| 4 | `db_row` | One-arm Dumbbell Row |
| 5 | `ohp` | Overhead Press |
| 6 | `db_shoulder_press` | Dumbbell Shoulder Press |
| 7 | `lateral_raise` | Lateral Raise |

### Group 3
| # | Exercise ID | Exercise Name |
|---|---|---|
| 1 | `face_pull` | Face Pull |
| 2 | `barbell_curl` | Barbell Curl |
| 3 | `hammer_curl` | Hammer Curl |
| 4 | `triceps_pushdown` | Triceps Pushdown |
| 5 | `skull_crusher` | Skull Crusher |
| 6 | `dips` | Dips |
| 7 | `squat` | Barbell Squat |

### Group 4
| # | Exercise ID | Exercise Name |
|---|---|---|
| 1 | `leg_press` | Leg Press |
| 2 | `goblet_squat` | Goblet Squat |
| 3 | `lunge` | Walking Lunge |
| 4 | `leg_extension` | Leg Extension |
| 5 | `rdl` | Romanian Deadlift |
| 6 | `leg_curl` | Leg Curl |

### Group 5
| # | Exercise ID | Exercise Name |
|---|---|---|
| 1 | `hip_thrust` | Hip Thrust |
| 2 | `glute_bridge` | Glute Bridge |
| 3 | `calf_raise` | Standing Calf Raise |
| 4 | `plank` | Plank |
| 5 | `cable_crunch` | Cable Crunch |
| 6 | `hanging_leg_raise` | Hanging Leg Raise |

---

## Video Generation Requirements

All generated videos must follow the same standards:

| Property | Requirement |
|---|---|
| Format | MP4 |
| Resolution | 720p |
| Duration | around 5 seconds |
| Text | No text or captions |
| Watermark | No watermark |
| Audio | No audio required |

## Exercise Demonstration Guidelines

Every video should:

- Show the correct exercise technique.
- Include the complete movement from starting to ending position.
- Use anatomically accurate human proportions.
- Show the required equipment clearly.
- Have smooth and natural movements.
- Avoid camera transitions and unnecessary effects.
- Avoid distorted body parts or unrealistic movements.
- Clearly demonstrate the primary target muscle's movement.

## File Naming Convention

Use the exact Exercise ID as the video filename.

**Examples:**

```text
bench_press.mp4
incline_db_press.mp4
lat_pulldown.mp4
barbell_curl.mp4
squat.mp4
```

## Submission Structure

Upload generated videos to the corresponding group folder:

```text
videos/
├── group_1/
├── group_2/
├── group_3/
├── group_4/
└── group_5/
```

## Important Notes

1. Each member is responsible for all exercises in their assigned group.
2. Use the same generation prompt template to maintain visual consistency.
3. Review every video before submission.
4. Make sure the generated movement accurately represents the actual exercise.
5. Do not upload duplicate videos.
6. Keep filenames identical to their Exercise IDs.

---

**Project:** Forma Fitness App  
**Purpose:** AI-generated exercise demonstration videos  
**Repository:** Forma-Exercise-Videos