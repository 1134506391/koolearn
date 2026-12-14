# Edit Script Template（大文件安全编辑模板）

error-log.md / grammer.md 行数多、相似行多，必须用「索引定位 + Rep failsafe + 前向重建」的 PowerShell 脚本修改。下面是可复用骨架，按需填入目标文件路径、行号和替换内容。

## 运行方式

`.ps1` 默认被 PowerShell 执行策略阻止，**不要改策略**，这样运行：

```powershell
powershell -NoProfile -Command "Invoke-Expression ([System.IO.File]::ReadAllText('D:\self\koolearn\_tmp_edit.ps1', [System.Text.Encoding]::UTF8))"
```

脚本验证通过后，用 DeleteFile 工具删掉 `_tmp_edit.ps1`（不要用 shell rm）。

## 骨架：Rep 修改 + 指定位置插入新行

```powershell
$path = 'D:\self\koolearn\write\error-log.md'
$lines = [System.IO.File]::ReadAllLines($path, [System.Text.Encoding]::UTF8)

# ---- failsafe 替换：锚点不存在就抛错，不写盘 ----
function Rep($idx, $old, $new) {
    if (-not $lines[$idx].Contains($old)) {
        throw "Rep failed at line $($idx+1): expected to find '$old'"
    }
    $script:lines[$idx] = $lines[$idx].Replace($old, $new)
}

# ---- 0-based 行号 = Read/Grep 的 1-based 行号 - 1 ----
# 先做所有原地 Rep（不改变行数）
Rep 38  '| 215 |' '| **226** |'          # 例：改 count（先确认这行不含其它 215）
Rep 38  '4559-1'   '4559-1、4856-1'      # 例：追加出处

# ---- 需要在某行前插入新行：用 hashtable 记录（原始 0-based idx → 插入内容数组）----
$insertBefore = @{}
$insertBefore[99] = @(
    '| **Therefor** | Therefore | 2 | 407-1、4856-1 | 又错 | |',
    '| **imformation** | information | 2 | 4569-1、4856-1 | 又错 | |'
)

# ---- 前向重建：单遍遍历，先插入再 emit 当前行 ----
$result = New-Object System.Collections.Generic.List[string]
for ($i = 0; $i -lt $lines.Length; $i++) {
    if ($insertBefore.ContainsKey($i)) {
        foreach ($ins in $insertBefore[$i]) { [void]$result.Add($ins) }
    }
    [void]$result.Add($lines[$i])
}
# 表末尾追加的行，在循环后加：
# [void]$result.Add('| 4856 第 1 次 | 2026-12-14 | 12 | 0(漏译 0 处) | `media/4856.md` |')

# ---- 写回：UTF-8 无 BOM，保留原换行 ----
$raw = [System.IO.File]::ReadAllText($path)
$nl = if ($raw.IndexOf("`r`n") -ge 0) { "`r`n" } else { "`n" }
$hasTrailing = $raw.EndsWith("`n")
$out = [string]::Join($nl, $result)
if ($hasTrailing) { $out += $nl }
$utf8 = New-Object System.Text.UTF8Encoding($false)
[System.IO.File]::WriteAllText($path, $out, $utf8)
Write-Output "OK: wrote $($result.Count) lines"
```

## 对比表管道数断言

追加一列后，断言每一行管道数相同（列数+1），防止漏 `|` 导致列粘连：

```powershell
# 找到对比表起始行（按表头特征定位，不要硬编码行号）
$start = -1
for ($i = 0; $i -lt $lines.Length; $i++) {
    if ($lines[$i] -match '^\| 项目 \|' -and $lines[$i] -match '4856') { $start = $i; break }
}
if ($start -lt 0) { throw "comparison table header not found" }

# 从表头到空行之间的所有行，断言管道数 == 36（35 列）
$expected = 36
for ($i = $start; $i -lt $lines.Length; $i++) {
    $l = $lines[$i]
    if ($l.Trim() -eq '') { break }
    $pipes = ([regex]::Matches($l, '\|')).Count
    if ($pipes -ne $expected) { throw "line $($i+1) has $pipes pipes, expected $expected : $l" }
}
Write-Output "comparison table OK, all rows have $expected pipes"
```

## 行内多改的顺序（重要）

同一行要改「追加 example」+「改 count」+「改出处/status」时，**按这个顺序**，否则锚点会断：

1. 先追加 example / note 单元格内容（在行末尾加）
2. 再改 count 数字
3. 最后改出处列末尾和 status 词

原因：count 数字（如 `| 215 |`）常被后续 Rep 当作锚点的一部分，先改了数字，后面就匹配不到了。

## `.Replace()` 全替换陷阱

当某行的 status 词（如 `新`）和相邻 note 单元格开头相同（note 以 `新(...)` 开头）时：

```
| ... | 4569-1、3261-1 | 新 | 新(4569 错过 resport ...) |
```

不要拆成两个 Rep（一个改 `新`→`又错`，一个改 note）——第一个 Rep 会把 note 开头的 `新` 也吃掉，第二个 Rep 的锚点就没了，脚本抛错。

**正确做法**：用一个 Rep 覆盖从出处到 note 的整段：

```powershell
Rep $idx '4569-1、3261-1 | 新 | 新(4569 错过 resport' `
          '4569-1、3261-1、4856-1 | 又错 | 又错(4569 错过 resport'
```

## 回滚

脚本抛错时不会写盘（failsafe）。若怀疑磁盘已半写入，用 git 回滚单文件后重来：

```
git -C D:\self\koolearn checkout -- write/error-log.md
```
