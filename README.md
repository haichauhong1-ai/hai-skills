# hai-skills

Marketplace plugin cá nhân của Sếp Hải: skill video và motion graphics dùng chung cho Mac và Windows.

## Cài (làm 1 lần trên mỗi máy, gõ trong Claude Code)

```
/plugin marketplace add <github-user>/hai-skills
/plugin install charlie-motion@hai-skills
/plugin install bart-motion@hai-skills
/plugin install novitckii-edit@hai-skills
```

Cài từ thư mục trên máy (chưa cần GitHub):

```
/plugin marketplace add "C:\Users\Hai Chau\Documents\claude-skills\hai-skills"
```

Cập nhật sau khi sửa: `git push` ở máy này, máy kia chạy `/plugin marketplace update hai-skills`.

## Nhóm skill

| Plugin | Mac | Windows | Ghi chú |
|---|---|---|---|
| charlie-motion | có | có | Thuần SKILL.md, chạy ngay |
| bart-motion | có | có | Thuần SKILL.md, chạy ngay |
| novitckii-edit | có | chỉ trong WSL | Cần ffmpeg, Node 22+, Python 3.9+, `GROQ_API_KEY` |

Không đưa API key vào repo. Đặt `GROQ_API_KEY` trong biến môi trường của từng máy.

## Nguồn và giấy phép

Cả 3 plugin là bản đóng gói lại, giữ nguyên file LICENSE (MIT) của tác giả:
charlie947/motion-graphics-skills, Barty-Bart/motion-graphics, artemnovitckii/claude-editing-skills.
