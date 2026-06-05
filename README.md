# .github-workflows-scanner.yml
name: ETF Scanneron:  workflow_dispatch:  schedule:    - cron: "0 3 * * *"   # 9:00 AM ISTjobs:  test:    runs-on: ubuntu-latest    steps:      - name: Test workflow        run: echo "ETF Scanner is working!"
