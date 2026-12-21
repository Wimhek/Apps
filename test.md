```autoit

#Tidy_Parameters=/gd
; #INDEX# =======================================================================================================================
; Title .........: Markdown-codeblok maken
; Description ...: Omsluit AutoIt-code met een passende reeks backticks.
; Author ........: WHH en chatgpt
; Doel   ........: Snippets als codeblok opnemen in een README.md.
; Nog doen.......:
; Wijzigingen....: 21-12-2026 Eerste versie.
; ===============================================================================================================================

_ToonVoorbeeld()

Func _ToonVoorbeeld()
    Local $sCode = 'MsgBox(64, "Test", "Hallo Wim")'
    ConsoleWrite(_MarkdownCodeblok($sCode) & @CRLF)
EndFunc

; ===============================================================================================================================
; _MarkdownCodeblok
; ===============================================================================================================================
Func _MarkdownCodeblok($sCode)
    Local $sRand = "```"

    ; Kies een reeks die nergens in de code voorkomt.
    While StringInStr($sCode, $sRand) > 0
        $sRand &= "`"
    WEnd

    ; De afsluitende reeks moet op een eigen regel staan.
    If $sCode <> "" And StringRight($sCode, 1) <> @LF Then $sCode &= @CRLF

    Return $sRand & "autoit" & @CRLF & $sCode & $sRand
EndFunc











```
