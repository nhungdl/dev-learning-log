name: learning-log
on:
  schedule:
    - cron: '19 2 * * *'   # 09:19 giờ VN mỗi ngày
  workflow_dispatch:        # cho phép bấm chạy tay để thử
permissions:
  contents: write
jobs:
  log:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: |
          echo "- $(TZ=Asia/Ho_Chi_Minh date '+%Y-%m-%d %H:%M')" >> log.md
          git config user.name "nhungdl"
          git config user.email "132341600+nhungdl@users.noreply.github.com"
          git add log.md
          git commit -m "Daily log $(TZ=Asia/Ho_Chi_Minh date +%F)"
          git push
