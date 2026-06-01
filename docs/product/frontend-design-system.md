# Frontend Design System

## Mục Tiêu

Tạo một design system cho web app học tiếng Anh dùng Next.js và shadcn/ui, nhưng
có bản sắc riêng thay vì giữ giao diện mặc định.

Sản phẩm cần cảm giác:

- Tập trung, giúp người học viết nhiều hơn.
- Tin cậy như một writing coach.
- Ấm, sáng, có động lực nhưng không trẻ con.
- Rõ ràng khi so sánh tiếng Việt, tiếng Anh, lỗi và giải thích.

## Visual Direction

Tên hướng thiết kế: **Notebook Studio**.

Ý tưởng: giao diện như một bàn học hiện đại, kết hợp giấy ghi chú, highlight
màu mực và panel phân tích rõ ràng.

Không dùng purple-on-white mặc định. Không dùng dark mode làm mặc định. Dark
mode có thể thêm sau bằng token cùng hệ.

## Font

Đề xuất:

- Heading: `Fraunces` hoặc `Source Serif 4`.
- Body/UI: `Nunito Sans` hoặc `IBM Plex Sans`.
- Mono/code/example: `JetBrains Mono`.

Nếu chưa chọn font package ở implementation, dùng CSS variable để thay thế
sau mà không đổi component API.

## Color Tokens

```css
:root {
  --background: #fbf7ee;
  --foreground: #242017;

  --card: #fffdf8;
  --card-foreground: #242017;

  --primary: #1f6f5b;
  --primary-foreground: #f8fff9;

  --secondary: #f0dfb8;
  --secondary-foreground: #352914;

  --accent: #d96c3b;
  --accent-foreground: #fff8f3;

  --muted: #eee5d3;
  --muted-foreground: #706858;

  --success: #3d8b5b;
  --warning: #c88a1d;
  --danger: #b84a3a;
  --info: #3d6f9f;

  --border: #dfd2bb;
  --input: #e7dac4;
  --ring: #1f6f5b;
}
```

## Semantic Learning Colors

| Token | Mục đích | Màu |
| --- | --- | --- |
| `--learn-vietnamese` | Đoạn tiếng Việt nguồn | `#3d6f9f` |
| `--learn-english` | Bản tiếng Anh | `#1f6f5b` |
| `--learn-error` | Lỗi cần sửa | `#b84a3a` |
| `--learn-highlight` | Cụm hữu ích | `#f0c36a` |
| `--learn-explanation` | Ghi chú giải thích | `#7b6aa8` |

Màu semantic learning dùng cho badge, underline, callout và comparison view.
Không dùng chúng làm background lớn nếu contrast yếu.

## Spacing Và Radius

| Token | Giá trị |
| --- | --- |
| `--radius-sm` | `8px` |
| `--radius-md` | `14px` |
| `--radius-lg` | `22px` |
| `--space-1` | `4px` |
| `--space-2` | `8px` |
| `--space-3` | `12px` |
| `--space-4` | `16px` |
| `--space-6` | `24px` |
| `--space-8` | `32px` |

## Core Components

Wrap shadcn/ui primitives trong `packages/ui`:

| Component | Mục đích |
| --- | --- |
| `Button` | Primary, secondary, ghost, danger |
| `Card` | Panel bài học, panel kết quả |
| `Textarea` | Nhập tiếng Việt và bản thử tiếng Anh |
| `Select` | Chọn ngữ cảnh, độ khó |
| `Tabs` | Rewrite, Practice, Vocabulary |
| `Badge` | Context, difficulty, CEFR, mistake category |
| `Callout` | Giải thích, cảnh báo, mẹo học |
| `ProgressRing` | Điểm viết hoặc tiến bộ |
| `ComparisonPane` | So sánh bản thử, bản sửa, bản gợi ý |
| `VocabularyChip` | Cụm từ có thể lưu |
| `ReviewCard` | Thẻ ôn tập |
| `MetricCard` | Dashboard tiến bộ |

## Page Layouts

### Rewrite Studio

- Left column: input tiếng Việt, context, difficulty, action.
- Right column: output tiếng Anh.
- Bottom panels: explanation, vocabulary, save action.

Desktop dùng 12-column grid. Mobile chuyển thành single-column theo thứ tự:
input, action, output, explanation, vocabulary.

### Practice Mode

- Top: đoạn tiếng Việt nguồn.
- Middle: textarea bản thử tiếng Anh.
- After submit: comparison pane ba cột trên desktop, stacked cards trên mobile.

### Review

- Centered card để giảm distraction.
- Action rõ: nhớ/chưa nhớ hoặc đúng/sai.
- Sau mỗi câu trả lời hiển thị giải thích ngắn.

### Progress

- Metric cards ở đầu.
- Mistake categories và vocabulary retention bên dưới.
- Insight panel dùng ngôn ngữ đơn giản.

## Motion

Motion phải có mục đích:

- Stagger nhẹ khi result panels xuất hiện sau khi sinh output.
- Highlight cụm từ khi hover/focus vào explanation tương ứng.
- Review card flip hoặc slide nhẹ khi sang thẻ tiếp theo.

Tôn trọng `prefers-reduced-motion`.

## Accessibility

- Tất cả input có label thật, không chỉ placeholder.
- Error state phải có text, không chỉ màu.
- Keyboard navigation phải hoạt động cho form, tabs, review cards.
- Contrast tối thiểu WCAG AA cho body text và action chính.
- Các đoạn song ngữ cần `lang="vi"` và `lang="en"` khi phù hợp.

## shadcn/ui Rule

- Generated shadcn components chỉ là primitive baseline.
- Product UI dùng wrapper từ `packages/ui`.
- Không hardcode màu trực tiếp trong feature component.
- Không tạo variant mới nếu variant đó chỉ dùng một lần.
- Component feature-specific như `RewriteResultPanel` sống trong `apps/web`,
  không đưa vào design system nếu chưa reusable.

## Design System Implementation Story

Design system foundation nên được implement trong `HR-001`, trước khi xây
`US-001`, để các màn hình sau dùng chung token, layout và component wrapper.
