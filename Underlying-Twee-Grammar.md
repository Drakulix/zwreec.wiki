### Grammar

This grammar is unambiguous and left factored. Left recursion has been eliminated.

```


S
    :   Passage               Sf
    ;


Sf
    :   S
    |   ε
    ;


Passage
    :   TokPassageName        Passagef
    ;


Passagef
    :   TokTagStart           Tags                      TokTagEnd         PassageContent
    |   PassageContent
    ;


Tags
    :   TokTag                Tagsf
    ;


Tagsf
    :   Tags
    |   ε
    ;


PassageContent
    :   TokText               PassageContent
    |   Formatting            PassageContent
    |   TokFormatBullList     PassageContent
    |   TokFormatNumbList     PassageContent
    |   TokFormatHeading      PassageContent
    |   Link                  PassageContent
    |   Macro                 PassageContent
    |   TokFormatIndentBlock  PassageContent
    |   TokHorizontalLine     PassageContent
    |   TokNewline            PassageContent
    |   ε
    ;


Formatting
    :   BoldFormatting
    |   ItalicsFormatting
    |   UnderlineFormatting
    |   StrikeFormatting
    |   SubFormatting
    |   SupFormatting
    |   MonoFormatting
    ;


BoldFormatting
    :   TokFormatBoldStart    PassageContent            TokFormatBoldEnd
    ;


ItalicsFormatting
    :   TokFormatItalicStart  PassageContent            TokFormatItalicEnd
    ;


UnderlineFormatting
    :   TokFormatUnderStart   PassageContent            TokFormatUnderEnd
    ;


StrikeFormatting
    :   TokFormatStrikeStart  PassageContent            TokFormatStrikeEnd
    ;


SubFormatting
    :   TokFormatSubStart     PassageContent            TokFormatSubEnd
    ;


SupFormatting
    :   TokFormatSupStart     PassageContent            TokFormatSupEnd
    ;


MonoFormatting
    :   TokFormatMonoStart    MonoContent               TokFormatMonoEnd
    ;


MonoContent
    :   TokText               MonoContent
    |   ε
    ;


Link
    :   TokPassageLink        Linkf
    ;


Linkf
    :   TokVarSetStart        ExpressionList            TokVarSetEnd
    |   ε
    ;


Macro
    :   TokMacroSet           ExpressionList            TokMacroEnd
    |   TokMacroDisplay       ExpressionList            TokMacroEnd
    |   TokMacroIf            ExpressionList            TokMacroEnd                 PassageContent              ElseIf            EndIf
    |   TokMacroPrint         ExpressionList            TokMacroEnd
    |   TokMacroSilently      TokMacroEnd               PassageContent              TokMacroEndSilently         TokMacroEnd
    |   TokMacroNoBr          TokMacroEnd               PassageContent              TokMacroEndNoBr             TokMacroEnd
    |   TokMacroVar           TokMacroEnd
    |   TokMacroPassageName   TokMacroEnd
    |   TokMacroStart
    ;


ElseIf
    :   TokMacroElseIf        ExpressionList            TokMacroEnd                 PassageContent              ElseIf
    |   ε
    ;


EndIf
    :   TokMacroElse          TokMacroEnd               PassageContent              TokMacroEndIf               TokMacroEnd
    |   TokMacroEndIf         TokMacroEnd
    ;


ExpressionList
    :   Expression            ExpressionListf
    ;


ExpressionListf
    :   TokSemiColon          ExpressionList
    |   ε
    ;


Expression
    :   AssignVariable
    |   E
    ;

/// Start of expression definition
// ensures operator precedence and left associativity by using different levels of precedence
// operators on the same line have the same associativity and precedence
// for further information see Dragon Book page 49

E
    :   T                     E2
    ;


E2
    :   TokCompOp(or)         T                         E2
    |   ε
    ;


T
    :   B                     T2
    ;


T2
    :   TokCompOp(and)        B                         T2
    |   ε
    ;


B
    :   F                     B2
    ;


B2
    :   TokCompOp(is)         F                         B2
    |   TokCompOp(==)         F                         B2
    |   TokCompOp(eq)         F                         B2
    |   TokCompOp(neq)        F                         B2
    |   TokCompOp(>)          F                         B2
    |   TokCompOp(gt)         F                         B2
    |   TokCompOp(>=)         F                         B2
    |   TokCompOp(gte)        F                         B2
    |   TokCompOp(<)          F                         B2
    |   TokCompOp(lt)         F                         B2
    |   TokCompOp(<=)         F                         B2
    |   TokCompOp(lte)        F                         B2
    |   ε
    ;


F
    :   G                     F2
    ;


F2
    :   TokNumOp(+)           G                         F2
    |   TokNumOp(-)           G                         F2
    |   ε
    ;

G
    :   H                     G2
    ;


G2
    :   TokNumOp(*)           H                         G2
    |   TokNumOp(/)           H                         G2
    |   TokNumOp(%)           H                         G2
    |   ε
    ;


H
    :   TokNumOp(-)           H
    |   TokCompOp(Not)        H
    |   TokBracketOpen        Expression                TokBracketClose
    |   DataType
    |   Function
    |   TokVariable
    ;

/// End of expression definition

Function
    :   TokFunction           Functionf
    ;


Functionf
    :   Arguments             TokArgsEnd
    |   TokArgsEnd
    ;


Arguments
    :   Expression            Argumentsf
    ;


Argumentsf
    :   TokColon              Arguments
    |   ε
    ;


AssignVariable
    :   TokAssign                 E
    ;


DataType
    :   TokInt
    |   TokFloat
    |   TokString
    |   TokBool
    ;

```

### FIRST Sets

```
FIRST(S) =                          { TokPassageName }
FIRST(Sf) =                         { TokPassageName , ε }
FIRST(Passage) =                    { TokPassageName }
FIRST(Passagef) =                   { TokTagStart , TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart , TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart , TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink , TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently , TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock , TokHorizontalLine , TokNewline , ε }
FIRST(Tags) =                       { TokTag }
FIRST(Tagsf) =                      { TokTag , ε }
FIRST(PassageContent) =             { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart , TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart , TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink , TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently , TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock , TokHorizontalLine , TokNewline , ε }
FIRST(Formatting) =                 { TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart , TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart }
FIRST(Boldformatting) =             { TokFormatBoldStart }
FIRST(ItalicsFormatting) =          { TokFormatItalicStart }
FIRST(UnderlineFormatting) =        { TokFormatUnderStart }
FIRST(StrikeFormatting) =           { TokFormatStrikeStart }
FIRST(SubFormatting) =              { TokFormatSubStart }
FIRST(SupFormatting) =              { TokFormatSupStart }
FIRST(MonoFormatting) =             { TokFormatMonoStart }
FIRST(MonoContent) =                { TokText , ε }
FIRST(Link) =                       { TokPassageLink }
FIRST(Linkf) =                      { TokVarSetStart , ε }
FIRST(Macro) =                      { TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently , TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart }
FIRST(ElseIf) =                     { TokMacroElseIf , ε }
FIRST(EndIf) =                      { TokMacroElse , TokMacroEndIf }
FIRST(ExpressionList) =             { TokAssign, TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(ExpressionListf) =            { TokSemiColon , ε }
FIRST(Expression) =                 { TokAssign, TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(E) =                          { TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(E2) =                         { TokCompOp(or) , ε }
FIRST(T) =                          { TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(T2) =                         { TokCompOp(and) , ε }
FIRST(B) =                          { TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(B2) =                         { TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) , TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) , TokCompOp(<=) , TokCompOp(lte) , ε }
FIRST(F) =                          { TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(F2) =                         { TokNumOp(+) , TokNumOp(-) , ε }
FIRST(G) =                          { TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(G2) =                         { TokNumOp(*) , TokNumOp(/) , TokNumOp(%) , ε }
FIRST(H) =                          { TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(Function) =                   { TokFunction }
FIRST(Functionf) =                  { TokAssign, TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable , TokArgsEnd }
FIRST(Arguments) =                  { TokAssign, TokNumOp(-) , TokCompOp(Not) , TokBracketOpen , TokInt , TokFloat , TokString , TokBool , TokFunction , TokVariable }
FIRST(Argumentsf) =                 { TokColon , ε }
FIRST(AssignVariable) =             { TokAssign }
FIRST(DataType) =                   { TokInt , TokFloat , TokString , TokBool }

```

### FOLLOW Sets

```

FOLLOW(S)                          = { FOLLOW(Sf) , $ }
                                   = { $ }

FOLLOW(Sf)                         = { FOLLOW(S) }
                                   = { $ }

FOLLOW(Passage)                    = { FIRST(Sf), FOLLOW(S) }
                                   = { TokPassageName , $ }

FOLLOW(Passagef)                   = { FOLLOW(Passage) }
                                   = { TokPassageName , $ }

FOLLOW(Tags)                       = { TokTagEnd , FOLLOW(Tagsf) }
                                   = { TokTagEnd }

FOLLOW(Tagsf)                      = { FOLLOW(Tags) }
                                   = { TokTagEnd }

FOLLOW(PassageContent)             = { FOLLOW(Passagef) , FOLLOW(PassageContent) , TokFormatBoldEnd , TokFormatItalicEnd ,
                                       TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd , TokFormatSupEnd ,
                                       FIRST(Macrof) , TokMacroEndSilently , TokMacroEndNoBr , TokMacroEndIf }
                                   = { TokPassageName , $ , TokFormatBoldEnd , TokFormatItalicEnd ,
                                       TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd , TokFormatSupEnd ,
                                       TokMacroElse , TokMacroElseIf , TokMacroEndIf , TokMacroEndSilently ,
                                       TokMacroEndNoBr }

FOLLOW(Formatting)                 = { FIRST(PassageContent) , FOLLOW(PassageContent) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(Boldformatting)             = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(ItalicsFormatting)          = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(UnderlineFormatting)        = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(StrikeFormatting)           = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(SubFormatting)              = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(SupFormatting)              = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(MonoFormatting)             = { FOLLOW(Formatting) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(MonoContent)                = { TokFormatMonoEnd , FOLLOW(MonoContent) }
                                   = { TokFormatMonoEnd }

FOLLOW(Link)                       = { FIRST(PassageContent) , FOLLOW(PassageContent) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(Linkf)                      = { FOLLOW(Link) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(Macro)                      = FIRST(PassageContent) , FOLLOW(PassageContent)
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(ElseIf)                     = { FIRST(EndIf) }
                                   = { TokMacroElse , TokMacroEndIf }

FOLLOW(EndIf)                      = { FOLLOW(Macro) }
                                   = { TokText , TokFormatBoldStart , TokFormatItalicStart , TokFormatUnderStart ,
                                       TokFormatStrikeStart , TokFormatSubStart , TokFormatSupStart , TokFormatMonoStart ,
                                       TokFormatBullList , TokFormatNumbList , TokFormatHeading , TokPassageLink ,
                                       TokMacroSet , TokMacroDisplay , TokMacroIf ,  TokMacroPrint , TokMacroSilently ,
                                       TokMacroNoBr , TokMacroVar , TokMacroPassageName , TokMacroStart , TokFormatIndentBlock ,
                                       TokHorizontalLine , TokNewline , TokPassageName , $ , TokFormatBoldEnd ,
                                       TokFormatItalicEnd , TokFormatUnderEnd , TokFormatStrikeEnd , TokFormatSubEnd ,
                                       TokFormatSupEnd , TokMacroElse , TokMacroElseIf , TokMacroEndIf ,
                                       TokMacroEndSilently , TokMacroEndNoBr  }

FOLLOW(ExpressionList)             = { TokVarSetEnd , TokMacroEnd , FOLLOW(ExpressionListf) }
                                   = { TokVarSetEnd , TokMacroEnd }

FOLLOW(ExpressionListf)            = { FOLLOW(ExpressionList) }
                                   = { TokVarSetEnd , TokMacroEnd }

FOLLOW(Expression)                 = { FIRST(ExpressionListf) , FOLLOW(ExpressionList) , TokBracketClose ,
                                       FIRST(Argumentsf) , FOLLOW(Arguments) }
                                   = { TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon ,
                                       TokArgsEnd }

FOLLOW(E)                          = { FOLLOW(Expression) , FOLLOW(AssignVariable) }
                                   = { TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon ,
                                       TokArgsEnd }

FOLLOW(E2)                         = { FOLLOW(E) , FOLLOW(E2) }
                                   = { TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon ,
                                       TokArgsEnd }

FOLLOW(T)                          = { FIRST(E2) , FOLLOW(E) , FOLLOW(E2) }
                                   = { TokCompOp(or) , TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose ,
                                       TokColon , TokArgsEnd }

FOLLOW(T2)                         = { FOLLOW(T) , FOLLOW(T2) }
                                   = { TokCompOp(or) , TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose ,
                                       TokColon , TokArgsEnd }

FOLLOW(B)                          = { FIRST(T2) , FOLLOW(T) , FOLLOW(T2) }
                                   = { TokCompOp(and) , TokCompOp(or) , TokSemiColon , TokVarSetEnd , TokMacroEnd ,
                                       TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(B2)                         = { FOLLOW(B) , FOLLOW(B2) }
                                   = { TokCompOp(and) , TokCompOp(or) , TokSemiColon , ε , TokVarSetEnd , TokMacroEnd ,
                                       TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(F)                          = { FIRST(B2) , FOLLOW(B) , FOLLOW(B2) }
                                   = { TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) ,
                                       TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) ,
                                       TokCompOp(<=) , TokCompOp(lte) , TokCompOp(and) , TokCompOp(or) , TokSemiColon ,
                                       TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(F2)                         = { FOLLOW(F) , FOLLOW(F2) }
                                   = { TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) ,
                                       TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) ,
                                       TokCompOp(<=) , TokCompOp(lte) , TokCompOp(and) , TokCompOp(or) , TokSemiColon ,
                                       TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(G)                          = { FIRST(F2), FOLLOW(F) , FOLLOW(F2) }
                                   = { TokNumOp(+) , TokNumOp(-) , TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) ,
                                       TokCompOp(neq) , TokCompOp(>) , TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) ,
                                       TokCompOp(<) , TokCompOp(lt) , TokCompOp(<=) , TokCompOp(lte)TokCompOp(and) ,
                                       TokCompOp(or) , TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose ,
                                       TokColon , TokArgsEnd }

FOLLOW(G2)                         = { FOLLOW(G) , FOLLOW(G2) }
                                   = { TokNumOp(+) , TokNumOp(-) , TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) ,
                                       TokCompOp(neq) , TokCompOp(>) , TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) ,
                                       TokCompOp(<) , TokCompOp(lt) , TokCompOp(<=) , TokCompOp(lte)TokCompOp(and) ,
                                       TokCompOp(or) , TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose ,
                                       TokColon , TokArgsEnd }

FOLLOW(H)                          = { FIRST(G2) , FOLLOW(G) , FOLLOW(G2) , FOLLOW(H) }
                                   = { TokNumOp(*) , TokNumOp(/) , TokNumOp(%) , TokNumOp(+) , TokNumOp(-) ,
                                       TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) ,
                                       TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) ,
                                       TokCompOp(<=) , TokCompOp(lte)TokCompOp(and) , TokCompOp(or) , TokSemiColon ,
                                       TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(Function)                   = { FOLLOW(H) }
                                   = { TokNumOp(*) , TokNumOp(/) , TokNumOp(%) , TokNumOp(+) , TokNumOp(-) ,
                                       TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) ,
                                       TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) ,
                                       TokCompOp(<=) , TokCompOp(lte)TokCompOp(and) , TokCompOp(or) , TokSemiColon ,
                                       TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(Functionf)                  = { FOLLOW(Function) }
                                   = { TokNumOp(*) , TokNumOp(/) , TokNumOp(%) , TokNumOp(+) , TokNumOp(-) ,
                                       TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) ,
                                       TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) ,
                                       TokCompOp(<=) , TokCompOp(lte)TokCompOp(and) , TokCompOp(or) , TokSemiColon ,
                                       TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon , TokArgsEnd }

FOLLOW(Arguments)                  = { TokArgsEnd , FOLLOW(Argumentsf) }
                                   = { TokArgsEnd }

FOLLOW(Argumentsf)                 = { FOLLOW(Arguments) }
                                   = { TokArgsEnd }

FOLLOW(AssignVariable)             = { FOLLOW(Expression) }
                                   = { TokSemiColon , TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon ,
                                       TokArgsEnd }

FOLLOW(DataType)                   = { FOLLOW(H) }
                                   = { TokNumOp(*) , TokNumOp(/) , TokNumOp(%) , TokNumOp(+) , TokNumOp(-) ,
                                       TokCompOp(is) , TokCompOp(==) , TokCompOp(eq) , TokCompOp(neq) , TokCompOp(>) ,
                                       TokCompOp(gt) , TokCompOp(>=) , TokCompOp(gte) , TokCompOp(<) , TokCompOp(lt) ,
                                       TokCompOp(<=) , TokCompOp(lte)TokCompOp(and) , TokCompOp(or) , TokSemiColon ,
                                       TokVarSetEnd , TokMacroEnd , TokBracketClose , TokColon , TokArgsEnd }

```