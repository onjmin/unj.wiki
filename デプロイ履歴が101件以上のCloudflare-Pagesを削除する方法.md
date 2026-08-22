```ps
while ($true) {
    # 1ページ分（最大15件）のデプロイIDを取得し、重複を排除
    $deployments = npx wrangler pages deployment list --project-name=unj | 
      Select-String -Pattern '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' -AllMatches | 
      ForEach-Object { $_.Matches.Value } | 
      Select-Object -Unique

    # 取得できた件数が1件以下（最新の保護分のみ）になったら終了
    if ($deployments.Count -le 1) {
        Write-Host "削除対象の古いデプロイがなくなりました！" -ForegroundColor Green
        break
    }

    # 最新（一番上）の1件を除いた古いものをすべて削除
    $deployments | Select-Object -Skip 1 | ForEach-Object {
        Write-Host "Deleting old deployment ID: $_"
        npx wrangler pages deployment delete $_ --project-name=unj --force
        Start-Sleep -Milliseconds 300
    }
    
    Write-Host "--- 1バッチ終了、次の古いデプロイを読み込みます ---"
    Start-Sleep -Seconds 1
}
```