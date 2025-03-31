■EXEL_INITモジュール
Option Explicit

Private Declare PtrSafe Function GetDesktopWindow Lib "user32" () As Long
Private Declare PtrSafe Function GetDC Lib "user32" ( _
    ByVal hWnd As Long) As Long
Private Declare PtrSafe Function GetDeviceCaps Lib "gdi32" ( _
    ByVal hdc As Long, ByVal nIndex As Long) As Long
Private Declare PtrSafe Function ReleaseDC Lib "user32" ( _
    ByVal hWnd As Long, ByVal hdc As Long) As Long

'GetDeviceCapsのnIndex設定値
Private Const LOGPIXELSX As Long = 88
Private Const LOGPIXELSY As Long = 90

'行高をピクセルで設定
Sub RowHeightPixcel(ByVal aRange As Range, aPixcel As Long)
    aRange.EntireRow.RowHeight = PixcelToPoint(aPixcel)
End Sub

'列幅をピクセルで指定
Sub ColumnWidthPixcel(ByVal aRange As Range, aPixcel As Long)
    Dim colRange As Range, colRange1c As Range
    Set colRange = aRange.EntireColumn
    Set colRange1c = colRange.Columns(1)
  
    Dim colWidth As Single
    Dim inc As Single, iSign As Integer, iSign2 As Integer
  
    '先頭列のみ大雑把に列幅を設定
    colWidth = WorksheetFunction.Round(aPixcel * 0.1 * GetDpi / LogicalPixcel, 1)
    colRange1c.ColumnWidth = colWidth
  
    '目標値の方向を1の±符号で
    iSign = IIf(PointToPixcel(colRange1c.Width) > aPixcel, -1, 1)
  
    '0.1単位で増減させて一致するまでループ
    Do
        'デバッグ込みで現在の幅を出力
        Debug.Print PointToPixcel(colRange1c.Width)
    
        '先頭列が目標値なら全列設定して終了
        If PointToPixcel(colRange1c.Width) = aPixcel Then
            Call CopyColumnWidth(colRange, colRange1c)
            Exit Sub
        End If
    
        '先頭列が最大値なら全列設定して終了
        If colRange1c.ColumnWidth = 255 Then
            Call CopyColumnWidth(colRange, colRange1c)
            Exit Sub
        End If
    
        '0.1単位で増減させる
        colWidth = WorksheetFunction.Round(colWidth + (0.1 * iSign), 1)
    
        '行き過ぎてしまったときの永久ループ対策
        iSign2 = IIf(PointToPixcel(colRange1c.Width) > aPixcel, -1, 1)
        If iSign <> iSign2 Then
            MsgBox "ダメ、おかしい"
            Exit Sub
        End If
    
        '先頭列のみ列幅を変更
        colRange1c.ColumnWidth = colWidth
    Loop
End Sub

Sub CopyColumnWidth(ByVal aRng1 As Range, ByVal aRng2 As Range)
    aRng1.ColumnWidth = aRng2.ColumnWidth
End Sub

'ポイントをピクセルに変換
Function PointToPixcel(ByVal aPoint As Single) As Long
    PointToPixcel = aPoint / 72 * LogicalPixcel
End Function

'ピクセルをポイントに変換
Function PixcelToPoint(ByVal aPixcel As Long) As Single
    PixcelToPoint = aPixcel * 72 / LogicalPixcel
End Function

'DPIを取得：ディスプレイの拡大率込
Public Function LogicalPixcel() As Long
    'デスクトップのウィンドウハンドルを取得
    Dim hWndDesk As Long
    hWndDesk = GetDesktopWindow()
  
    'デバイスコンテキストを取得
    Dim hDCDesk As Long
    hDCDesk = GetDC(hWndDesk)
  
    'デバイス固有情報を取得
    LogicalPixcel = GetDeviceCaps(hDCDesk, LOGPIXELSX)
  
    'デバイスコンテキストを解放
    Call ReleaseDC(hWndDesk, hDCDesk)
End Function

'DPIを取得：標準
Function GetDpi() As Long
    Const cSql As String = "Select * From Win32_DisplayConfiguration"
    With CreateObject("WbemScripting.SWbemLocator").ConnectServer
        GetDpi = .ExecQuery(cSql).ItemIndex(0).LogPixels
    End With
End Function


■MINESWEEPER_1_mainモジュール
Dim frag_hold As Integer
Sub FormShow()
    form_minesweeper.Show
End Sub

Sub 地雷除去マス作成(Optional mass As Integer = INIT_SQUARE_MINESWEEPER, Optional bomb_rate As Integer = INIT_BOMB_RATE)
    Dim i As Integer
    Dim j As Integer
    Dim ws As Worksheet
    Dim cnt_around_bomb As Integer
    Dim offset_row As Integer
    Dim offset_column As Integer
    Dim randomNumber As Double
    Dim btn As Object
    
    Application.ScreenUpdating = False  'エクセルの更新停止
    
    '爆弾保留無効(初期値)
    frag_hold = 0
    
    On Error Resume Next 'エラーによる停止無効化
    
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If ws Is Nothing Then
        MsgBox "ワークシート名を適切な名前にしてください"
        Exit Sub
    End If
    On Error GoTo 0 'エラーによる停止有効化
    
    If ws.Buttons(Application.Caller).Characters.Text = "スタート" Then
        ws.Buttons(Application.Caller).Characters.Text = "リスタート"
    End If
    
    'セルとボタン(ゲーム操作用ボタンを除く)の削除
    Call 全削除
    
    'ボタンを設置するマスに罫線を引く
    With ws.Range(Cells(ROW_BASE_MINESWEEPER, COLUMN_BASE_MINESWEEPER), Cells(ROW_BASE_MINESWEEPER + mass - 1, COLUMN_BASE_MINESWEEPER + mass - 1))
        .Borders.LineStyle = xlContinuous
        .BorderAround Weight:=xlMedium
        .Interior.Color = RGB(0, 0, 0)
        .HorizontalAlignment = xlCenter
        .Font.Size = 14
        .Font.Color = RGB(0, 0, 0)
    End With
    
    'ボタンの設置
    For i = 0 To mass - 1
        For j = 0 To mass - 1
            Call Randomize
            randomNumber = Rnd()    '爆弾設置をランダムにする用の乱数の設定
            
            '約20%の確率で爆弾を設置
            If randomNumber < (bomb_rate / 100) Then
                ws.Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Value = ChrW("&H" & "D83D") & ChrW("&H" & "DCA3")
            End If
            
            
            '設置するボタンのプロパティ
            'サイズ：セルと同等
            '名前：一番左上に設置するボタンから0基準「列目、行目」
            'テキスト：「押」
            With ws.Buttons.Add(Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Left, _
                                        Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Top, _
                                        Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Width, _
                                        Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Height)
                .name = i & "-" & j
                .OnAction = "ボタン削除"
                .Characters.Text = "押"
            End With
        Next j
    Next i
    
    '爆弾を設置していないマスに周りにある爆弾の数を記載
    For i = 0 To mass - 1
        For j = 0 To mass - 1
            If Not 爆弾マークか判定(ws.Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Value) = True Then
                For offset_row = -1 To 1
                    For offset_column = -1 To 1
                        If offset_row = 0 And offset_column = 0 Then GoTo Continue  'offset値が両方とも0の場合、飛ばす
                        If 爆弾マークか判定(ws.Cells(i + ROW_BASE_MINESWEEPER + offset_row, j + COLUMN_BASE_MINESWEEPER + offset_column).Value) = True Then cnt_around_bomb = cnt_around_bomb + 1
Continue:
                    Next offset_column
                Next offset_row
                ws.Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Value = cnt_around_bomb
                cnt_around_bomb = 0
            End If
        Next j
    Next i
    
    ws.Shapes("開始ボタン").TopLeftCell.Value = mass
    ws.Shapes("爆弾保留切替ボタン").TopLeftCell.Value = bomb_rate
    
    Application.ScreenUpdating = True  'エクセルの更新開始
End Sub

Sub 地雷除去マス作成_軽(Optional mass As Integer = INIT_SQUARE_MINESWEEPER, Optional bomb_rate As Integer = INIT_BOMB_RATE)
    Dim i As Integer
    Dim j As Integer
    Dim ws As Worksheet
    Dim cnt_around_bomb As Integer
    Dim offset_row As Integer
    Dim offset_column As Integer
    Dim randomNumber As Double
    Dim btn As Object
    
    Application.ScreenUpdating = False  'エクセルの更新停止
    
    '爆弾保留無効(初期値)
    frag_hold = 0
    
    On Error Resume Next 'エラーによる停止無効化
    
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If ws Is Nothing Then
        MsgBox "ワークシート名を適切な名前にしてください"
        Exit Sub
    End If
    On Error GoTo 0 'エラーによる停止有効化
    
    If ws.Buttons(Application.Caller).Characters.Text = "スタート" Then
        ws.Buttons(Application.Caller).Characters.Text = "リスタート"
    End If
    
    'セルとボタン(ゲーム操作用ボタンを除く)の削除
    Call 全削除
    
    'ボタンを設置するマスに罫線を引く
    With ws.Range(Cells(ROW_BASE_MINESWEEPER, COLUMN_BASE_MINESWEEPER), Cells(ROW_BASE_MINESWEEPER + mass - 1, COLUMN_BASE_MINESWEEPER + mass - 1))
        .Borders.LineStyle = xlContinuous
        .BorderAround Weight:=xlMedium
        .Interior.Color = RGB(0, 0, 0)
        .HorizontalAlignment = xlCenter
        .Font.Size = 14
        .Font.Color = RGB(0, 0, 0)
    End With
    
    'ボタンの設置
    For i = 0 To mass - 1
        For j = 0 To mass - 1
            '約20%の確率で爆弾を設置
            If randomNumber < (bomb_rate / 100) Then
                ws.Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Value = "爆"
            End If
            
            randomNumber = Rnd()    '爆弾設置をランダムにする用の乱数の設定
            '設置するボタンのプロパティ
            'サイズ：セルと同等
            '名前：一番左上に設置するボタンから0基準「列目、行目」
            'テキスト：「押」
            With ws.Buttons.Add(Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Left, _
                                        Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Top, _
                                        Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Width, _
                                        Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Height)
                .name = i & "-" & j
                .OnAction = "ボタン削除_軽"
                .Characters.Text = "押"
            End With
        Next j
    Next i
    
    '爆弾を設置していないマスに周りにある爆弾の数を記載
    For i = 0 To mass - 1
        For j = 0 To mass - 1
            If Not (ws.Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Value = "爆") Then
                For offset_row = -1 To 1
                    For offset_column = -1 To 1
                        If offset_row = 0 And offset_column = 0 Then GoTo Continue  'offset値が両方とも0の場合、飛ばす
                        If ws.Cells(i + ROW_BASE_MINESWEEPER + offset_row, j + COLUMN_BASE_MINESWEEPER + offset_column).Value = "爆" Then cnt_around_bomb = cnt_around_bomb + 1
Continue:
                    Next offset_column
                Next offset_row
                ws.Cells(i + ROW_BASE_MINESWEEPER, j + COLUMN_BASE_MINESWEEPER).Value = cnt_around_bomb
                cnt_around_bomb = 0
            End If
        Next j
    Next i
    
    g_mass = mass
    g_bomb_rate = bomb_rate

    Application.ScreenUpdating = True  'エクセルの更新開始
End Sub

Sub ボタン削除()
    Dim ws As Worksheet
    Dim btn_push As Object
    Dim i As Integer
    Dim j As Integer
    Dim shp As shape
    
    Dim btn_name As String
    Dim btn_row As Integer
    Dim btn_column As Integer
    Dim btn_delete_address As String
    
    On Error Resume Next
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If ws Is Nothing Then
        MsgBox "ワークシート名を適切な名前にしてください"
        Exit Sub
    End If
    On Error GoTo 0
    
    Application.ScreenUpdating = False
    '押されたボタンを取得
    Set btn_push = ws.Buttons(Application.Caller)

    If frag_hold = 1 Then
        If 旗マークか判定(btn_push.Characters.Text) = False Then
            btn_push.Characters.Text = ChrW("&H" & "D83D") & ChrW("&H" & "DEA9")
        ElseIf 旗マークか判定(btn_push.Characters.Text) = True Then
            btn_push.Characters.Text = "押"
        End If
        Exit Sub
    End If
    
    'ボタンが旗マークの場合、終了する
    If 旗マークか判定(btn_push.Characters.Text) = True Then
        Exit Sub
    End If
    
    'ボタンを削除する前に名前を取得しておく
    btn_name = btn_push.name
    
    '削除するボタンのセルが爆弾の場合、爆弾のボタンを全て削除
    If 爆弾マークか判定(btn_push.TopLeftCell.Value) = True Then
        For Each btn In ws.Buttons
            If 爆弾マークか判定(btn.TopLeftCell.Value) = True Then
                Call 色変え(str_address_change_color:=btn.TopLeftCell.address)
                btn.Delete
            End If
        Next btn
        Exit Sub
    End If

    Call 色変え(str_address_change_color:=btn_push.TopLeftCell.address)
    
    'ボタン削除
    btn_push.Delete
    
    '削除したボタンの周りのセルが「0」の場合、削除
    Call 周りを削除(ws, Split(btn_name, "-")(0), Split(btn_name, "-")(1))
    
    For Each btn In ws.Buttons
        If (btn.Characters.Text = "押" Or 旗マークか判定(btn.Characters.Text) = True) And btn.TopLeftCell.Value >= 0 And btn.TopLeftCell.Value <= 8 Then
            Exit Sub
        End If
    Next btn
    
    For Each btn In ws.Buttons
        If 爆弾マークか判定(btn.TopLeftCell.Value) = True Then
            ws.Range(btn.TopLeftCell.address).Interior.Color = RGB(0, 176, 240)
            btn.Delete
        End If
    Next btn
    Application.ScreenUpdating = True
    MsgBox "クリアしました"
End Sub

Sub ボタン削除_軽()
    Dim ws As Worksheet
    Dim btn As Object
    Dim i As Integer
    Dim j As Integer
    Dim shp As shape
    
    Dim btn_name As String
    Dim btn_row As Integer
    Dim btn_column As Integer
    Dim btn_delete_address As String
    
    On Error Resume Next
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If ws Is Nothing Then
        MsgBox "ワークシート名を適切な名前にしてください"
        Exit Sub
    End If
    On Error GoTo 0
    
    Application.ScreenUpdating = False
    '押されたボタンを取得
    Set btn = ws.Buttons(Application.Caller)

    If frag_hold = 1 Then
        If btn.Characters.Text = "押" Then
            btn.Characters.Text = "保"
        ElseIf btn.Characters.Text = "保" Then
            btn.Characters.Text = "押"
        End If
        Exit Sub
    End If
    
    'ボタンが旗マークの場合、終了する
    If btn.Characters.Text = "保" Then
        Exit Sub
    End If
    
    'ボタンを削除する前に名前を取得しておく
    btn_name = btn.name

    Call 色変え_軽(str_address_change_color:=btn.TopLeftCell.address)
    
    'ボタン削除
    btn.Delete
    
    '削除したボタンの周りのセルが「0」の場合、削除
    Call 周りを削除_軽(ws, Split(btn_name, "-")(0), Split(btn_name, "-")(1))
    
    For Each btn In ws.Buttons
        If (btn.Characters.Text = "押" Or btn.Characters.Text = "保") And btn.TopLeftCell.Value >= 0 And btn.TopLeftCell.Value <= 8 Then
            Exit Sub
        End If
    Next btn
    Application.ScreenUpdating = True
    MsgBox "クリアしました"
End Sub

Sub 周りを削除(ws, btn_row, btn_column)
    Dim shp As shape
    Dim shp_count As Integer
    Dim row As Integer
    Dim column As Integer
    
    'ボタンのアドレスを取得しておく
    row = btn_row + ROW_BASE_MINESWEEPER
    column = btn_column + COLUMN_BASE_MINESWEEPER
    
    'ボタンのセルが「0」でない場合、終了
    If ws.Cells(row, column).Value <> 0 Then
        Exit Sub
    End If
    
    On Error Resume Next
        
    For offset_row = -1 To 1
        For offset_column = -1 To 1
            If offset_row = 0 And offset_column = 0 Then GoTo Continue
            shp_count = ws.Shapes.Count
            Call 色変え(str_address_change_color:=ws.Shapes(btn_row + offset_row & "-" & btn_column + offset_column).TopLeftCell.address)
            ws.Shapes(btn_row + offset_row & "-" & btn_column + offset_column).Delete
            If shp_count > ws.Shapes.Count And ws.Cells(row + offset_row, column + offset_column).Value = 0 Then
                Call 周りを削除(ws, btn_row + offset_row, btn_column + offset_column)
            End If
Continue:
        Next offset_column
    Next offset_row
    On Error GoTo 0
End Sub

Sub 周りを削除_軽(ws, btn_row, btn_column)
    Dim shp As shape
    Dim shp_count As Integer
    Dim row As Integer
    Dim column As Integer
    
    'ボタンのアドレスを取得しておく
    row = btn_row + ROW_BASE_MINESWEEPER
    column = btn_column + COLUMN_BASE_MINESWEEPER
    
    'ボタンのセルが「0」でない場合、終了
    If ws.Cells(row, column).Value <> 0 Then
        Exit Sub
    End If
    
    On Error Resume Next
        
    For offset_row = -1 To 1
        For offset_column = -1 To 1
            If offset_row = 0 And offset_column = 0 Then GoTo Continue
            shp_count = ws.Shapes.Count
            Call 色変え_軽(str_address_change_color:=ws.Shapes(btn_row + offset_row & "-" & btn_column + offset_column).TopLeftCell.address)
            ws.Shapes(btn_row + offset_row & "-" & btn_column + offset_column).Delete
            If shp_count > ws.Shapes.Count And ws.Cells(row + offset_row, column + offset_column).Value = 0 Then
                Call 周りを削除_軽(ws, btn_row + offset_row, btn_column + offset_column)
            End If
Continue:
        Next offset_column
    Next offset_row
    On Error GoTo 0
End Sub

Sub 色変え(Optional row_change_color As Integer = 0, Optional column_change_color As Integer = 0, Optional str_address_change_color As String = "")
    Dim ws As Worksheet
    Dim row As Integer
    Dim column As Integer
    
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If (row_change_color = 0 Or column_change_color = 0) And Not (str_address_change_color = "") Then
        row = ws.Range(str_address_change_color).row
        column = ws.Range(str_address_change_color).column
    ElseIf row_change_color <> 0 And column_change_color <> 0 Then
        row = row_change_color
        column = column_change_color
    Else
        MsgBox "アドレス変やで"
        Exit Sub
    End If
    
    ws.Cells(row, column).Interior.Color = RGB(255, 255, 255)
    ws.Cells(row, column).Font.Bold = True
    ws.Cells(row, column).Font.name = "Nirmala UI"
    
    If ws.Cells(row, column).Value = 0 Then
        ws.Cells(row, column).Font.Color = RGB(255, 255, 255)
    ElseIf ws.Cells(row, column).Value = 1 Then
        ws.Cells(row, column).Font.Color = RGB(0, 112, 192)
    ElseIf ws.Cells(row, column).Value = 2 Then
        ws.Cells(row, column).Font.Color = RGB(0, 176, 80)
    ElseIf ws.Cells(row, column).Value = 3 Then
        ws.Cells(row, column).Font.Color = RGB(255, 0, 0)
    ElseIf ws.Cells(row, column).Value = 4 Then
        ws.Cells(row, column).Font.Color = RGB(112, 48, 160)
    ElseIf ws.Cells(row, column).Value = 5 Then
        ws.Cells(row, column).Font.Color = RGB(214, 0, 0)
    ElseIf ws.Cells(row, column).Value = 6 Then
        ws.Cells(row, column).Font.Color = RGB(84, 130, 53)
    ElseIf ws.Cells(row, column).Value = 7 Then
        ws.Cells(row, column).Font.Color = RGB(0, 0, 0)
    ElseIf 爆弾マークか判定(ws.Cells(row, column).Value) = True Then
        With ws.Cells(row, column)
            .Font.Color = RGB(0, 0, 0)
            .Font.Size = 12
            .Interior.Color = RGB(255, 60, 60)
            .VerticalAlignment = xlBottom '下詰め
        End With
    Else
        MsgBox "セルの中身変やで"
        Exit Sub
    End If
End Sub

Sub 色変え_軽(Optional row_change_color As Integer = 0, Optional column_change_color As Integer = 0, Optional str_address_change_color As String = "")
    Dim ws As Worksheet
    Dim row As Integer
    Dim column As Integer
    
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If (row_change_color = 0 Or column_change_color = 0) And Not (str_address_change_color = "") Then
        row = ws.Range(str_address_change_color).row
        column = ws.Range(str_address_change_color).column
    ElseIf row_change_color <> 0 And column_change_color <> 0 Then
        row = row_change_color
        column = column_change_color
    Else
        MsgBox "アドレス変やで"
        Exit Sub
    End If
    
    With ws.Cells(row, column)
        .Interior.Color = RGB(255, 255, 255)
        .Font.Color = RGB(0, 0, 0)
    End With
End Sub

Function 旗マークか判定(str_target) As Boolean
    旗マークか判定 = 文字コード等値判定(str_target, "D83D", "DEA9")
End Function

Function 爆弾マークか判定(str_target) As Boolean
    爆弾マークか判定 = 文字コード等値判定(str_target, "D83D", "DCA3")
End Function

Function 文字コード等値判定(str_target, ParamArray str_array() As Variant) As Boolean
    Dim i As Long, str_src(1) As String, str_src_join As String, str_target_join As String
    文字コード等値判定 = False
    
    str_src_join = Join(str_array, "")
    str_target_join = ""
    
    For i = 1 To Len(str_target)   '複数の文字コードで形成されている可能性があるためループさせる
        str_target_join = str_target_join & Hex(AscW(Mid(str_target, i, 1)))
    Next
    
    If str_src_join = str_target_join Then
        文字コード等値判定 = True
    Else
        文字コード等値判定 = False
    End If
End Function

Sub 全削除()
    Dim ws As Worksheet
    Dim square_minesweeper As Integer
    Dim bomb_rate As Integer
    
    On Error Resume Next
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If ws Is Nothing Then
        MsgBox "ワークシート名を適切な名前にしてください"
        Exit Sub
    End If
    On Error GoTo 0
    
    square_minesweeper = ws.Cells(START_BUTTON_UP + 1, START_BUTTON_LEFT + 1).Value
    bomb_rate = ws.Cells(BOMBCHANGE_BUTTON_UP + 1, BOMBCHANGE_BUTTON_LEFT + 1).Value
    
    ws.Range(Cells(ROW_BASE_MINESWEEPER, COLUMN_BASE_MINESWEEPER), Cells(ROW_BASE_MINESWEEPER + mass, COLUMN_BASE_MINESWEEPER + mass)).Clear
    ws.Cells.Clear
    
    ws.Cells(START_BUTTON_UP + 1, START_BUTTON_LEFT + 1).Value = square_minesweeper
    ws.Cells(BOMBCHANGE_BUTTON_UP + 1, BOMBCHANGE_BUTTON_LEFT + 1).Value = bomb_rate
    
    For Each btn In ws.Shapes
        If btn.AlternativeText = "押" Or 旗マークか判定(btn.AlternativeText) = True Or btn.name = "爆弾" Then btn.Delete
    Next btn
    
End Sub

Sub 爆弾保留切替()
    Dim ws As Worksheet
    Dim btn As Object
    
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    
    Set btn = ws.Buttons(Application.Caller)
    If frag_hold = 0 Then
        btn.Characters.Text = "保留有効中"
        frag_hold = 1
    ElseIf frag_hold = 1 Then
        btn.Characters.Text = "保留無効中"
        frag_hold = 0
    Else
        MsgBox "エラー：「frag_hold」"
        Exit Sub
    End If
    
End Sub

Sub 隠滅()
    Application.ScreenUpdating = False  'エクセルの更新停止
    
    ActiveSheet.Cells.Clear
    ActiveSheet.Shapes.SelectAll
    Selection.Delete
    ActiveSheet.name = "Sheet_1"
    Call ColumnWidthPixcel(ActiveSheet.Cells, 104)
    Call RowHeightPixcel(ActiveSheet.Cells, 36)
    ActiveWindow.Zoom = False
    With ActiveSheet.Buttons.Add(Cells(1, 1).Left, Cells(1, 1).Top, 60, 20)
            .OnAction = "初期化"
            .Characters.Text = "初期化"
            .Font.Size = 14
            .name = "初期化ボタン"
    End With
    ActiveSheet.Range("A1").Select
    
    On Error Resume Next
    ActiveSheet.Unprotect Password:="0117"
    On Error GoTo 0
    
    Application.ScreenUpdating = True  'エクセルの更新停止
End Sub

Sub 初期化()
    Dim ws As Worksheet
    Dim leng As Integer
    Dim myRange As Range
    
    frag_hold = 0
    
    ActiveSheet.name = "地雷除去"
    Set ws = Worksheets("地雷除去")
    Set myRange = ws.Cells

    Application.ScreenUpdating = False
    
    ws.Protect UserInterfaceOnly:=True, Password:="0117"
    
    ws.Shapes("初期化ボタン").Delete
    
    Call ColumnWidthPixcel(myRange, CELL_LENGTH)
    Call RowHeightPixcel(myRange, CELL_LENGTH)
    
    leng = CELL_LENGTH
    
    With ws.Buttons.Add((leng / 2) * START_BUTTON_LEFT, (leng / 2) * START_BUTTON_UP, leng * 1.5, leng / 2)
                    .OnAction = "FormShow"
                    .Characters.Text = "スタート"
                    .Font.Size = 9
                    .name = "開始ボタン"
    End With
    
    ws.Shapes("開始ボタン").TopLeftCell.Value = INIT_SQUARE_MINESWEEPER
    
    With ws.Buttons.Add((leng / 2) * BOMBCHANGE_BUTTON_LEFT, (leng / 2) * BOMBCHANGE_BUTTON_UP, leng * 1.5, leng / 2)
                    .OnAction = "爆弾保留切替"
                    .Characters.Text = "保留無効中"
                    .Font.Size = 9
                    .name = "爆弾保留切替ボタン"
    End With
    
    ws.Shapes("爆弾保留切替ボタン").TopLeftCell.Value = INIT_BOMB_RATE
    
    With ws.Buttons.Add((leng / 2) * RESET_BUTTON_LEFT, (leng / 2) * RESET_BUTTON_UP, leng * 1.5, leng / 2)
                    .OnAction = "全削除"
                    .Characters.Text = "リセット"
                    .Font.Size = 9
                    .name = "リセットボタン"
    End With
    With ws.Buttons.Add((leng / 2) * ESCAPE_BUTTON_LEFT, (leng / 2) * ESCAPE_BUTTON_UP, leng * 1.5, leng / 2)
                    .OnAction = "隠滅"
                    .Characters.Text = "緊急脱出"
                    .Font.Size = 9
                    .name = "全削除ボタン"
    End With
    
    Application.ScreenUpdating = True
End Sub

■MINESWEEPER_2_constモジュール
Public Const ROW_BASE_MINESWEEPER = 4
Public Const COLUMN_BASE_MINESWEEPER = 2

Public Const INIT_SQUARE_MINESWEEPER = 20
Public Const INIT_BOMB_RATE = 15

Public Const CELL_LENGTH = 36
Public Const START_BUTTON_UP = 1
Public Const START_BUTTON_LEFT = 1
Public Const BOMBCHANGE_BUTTON_UP = 1
Public Const BOMBCHANGE_BUTTON_LEFT = 5
Public Const RESET_BUTTON_UP = 1
Public Const RESET_BUTTON_LEFT = 9
Public Const ESCAPE_BUTTON_UP = 1
Public Const ESCAPE_BUTTON_LEFT = 13

■ユーザーモジュール(オブジェクト名：form_minesweeper)
Private Sub Closebutton_form_minesweeper_Click()
     form_minesweeper.Hide
End Sub

Private Sub Resetbutton_bomb_rate_Click()
    Me.textbox_bomb_rate = INIT_BOMB_RATE
    Me.SpinButton_bomb_rate.Value = Me.textbox_bomb_rate
End Sub

Private Sub Resetbutton_mass_Click()
    Me.textbox_mass = INIT_SQUARE_MINESWEEPER
    Me.SpinButton_mass.Value = Me.textbox_mass
End Sub

Private Sub SpinButton_mass_Change()
    Me.textbox_mass = SpinButton_mass.Value
End Sub

Private Sub SpinButton_bomb_rate_Change()
    Me.textbox_bomb_rate = SpinButton_bomb_rate.Value
End Sub

Private Sub textbox_bomb_rate_Exit(ByVal Cancel As MSForms.ReturnBoolean)
    Me.SpinButton_bomb_rate.Value = textbox_bomb_rate.Value
End Sub

Private Sub textbox_mass_Exit(ByVal Cancel As MSForms.ReturnBoolean)
    Me.SpinButton_mass.Value = textbox_mass.Value
End Sub

'ユーザーフォームオブジェクトを定義して、引数を渡すとできそう。
Private Sub UserForm_Initialize()
    Dim ws As Worksheet
        
    On Error Resume Next 'エラーによる停止無効化
    
    Set ws = ThisWorkbook.Worksheets("地雷除去")
    If ws Is Nothing Then
        MsgBox "ワークシート名を適切な名前にしてください"
        Exit Sub
    End If
    On Error GoTo 0 'エラーによる停止有効化
    
    If ws.Shapes("開始ボタン").TopLeftCell.Value <= 0 Then ws.Shapes("開始ボタン").TopLeftCell.Value = INIT_SQUARE_MINESWEEPER
    If ws.Shapes("爆弾保留切替ボタン").TopLeftCell.Value <= 0 Then ws.Shapes("爆弾保留切替ボタン").TopLeftCell.Value = INIT_BOMB_RATE
    
    Me.SpinButton_mass.Max = 100
    Me.SpinButton_mass.Min = 2
    Me.SpinButton_bomb_rate.Max = 100
    Me.SpinButton_bomb_rate.Min = 2
    Me.textbox_mass = ws.Shapes("開始ボタン").TopLeftCell.Value
    Me.textbox_bomb_rate = ws.Shapes("爆弾保留切替ボタン").TopLeftCell.Value
    Me.SpinButton_mass.Value = Me.textbox_mass
    Me.SpinButton_bomb_rate.Value = Me.textbox_bomb_rate
    Me.CheckBox_lowmode = False
End Sub

Private Sub Startbutton_minesweeper_Click()
    If Me.textbox_mass <= 0 Or Me.textbox_bomb_rate <= 0 Then
        MsgBox "値が不正です"
        Exit Sub
    End If
    If Me.CheckBox_lowmode = True Then
        Call 地雷除去マス作成_軽(Me.textbox_mass, Me.textbox_bomb_rate)
    Else
        Call 地雷除去マス作成(Me.textbox_mass, Me.textbox_bomb_rate)
    End If
    Unload Me
End Sub

Private Sub UserForm_Click()

End Sub

■ヌメロン
Sub 数生成()
    Dim master_num_array() As Variant
    Dim digit As Integer, i As Integer
    Dim rnd_hold As Integer
    
    ActiveSheet.Cells.Clear

    digit = 3
    ReDim master_num_array(digit - 1)
    
    For i = 0 To UBound(master_num_array)
        master_num_array(i) = "未"
    Next i
    
    For i = 0 To UBound(master_num_array)
Continue:
        Call Randomize
        rnd_hold = Int(10 * Round(Rnd(), 1))
        If rnd_hold = 10 Then rnd_hold = 0
        Debug.Print rnd_hold
        For Each master_num In master_num_array
            If master_num = rnd_hold Then
                GoTo Continue
            End If
        Next master_num
        master_num_array(i) = rnd_hold
        Cells(2, 2 + i).Value = rnd_hold
    Next i
End Sub

Sub 数当て()
    Dim in_num_array(), master_num_array() As Variant
    Dim digit As Integer, i As Integer, j As Integer
    Dim rnd_hold As Integer
    Dim hit_num As Integer
    Dim byte_num As Integer

    digit = 3
    ReDim in_num_array(digit - 1)
    ReDim master_num_array(digit - 1)

    For i = 0 To UBound(master_num_array)
        master_num_array(i) = Cells(2, 2 + i).Value
        in_num_array(i) = Cells(4, 2 + i).Value
    Next i
    
    hit_num = 0
    byte_num = 0
    
    For Each in_num In in_num_array
        For Each master_num In master_num_array
        Next master_num
    Next in_num
    For i = 0 To UBound(master_num_array)
        For j = 0 To UBound(in_num_array)
            If in_num_array(j) = master_num_array(i) And j = i Then
                hit_num = hit_num + 1
            ElseIf in_num_array(j) = master_num_array(i) Then
                byte_num = byte_num + 1
            End If
        Next j
    Next i
    Cells(3, 2).Value = hit_num & "ヒット、" & byte_num & "バイト"
    
    Rows("5:5").Select
    Selection.Insert Shift:=xlDown, CopyOrigin:=xlFormatFromLeftOrAbove
    Range(Cells(4, 2), Cells(4, 2 + digit)).Select
    Selection.Copy
    Cells(5, 2).Select
    ActiveSheet.Paste
    Cells(3, 2).Select
    Application.CutCopyMode = False
    Selection.Copy
    Cells(5, 7).Select
    ActiveSheet.Paste
End Sub


