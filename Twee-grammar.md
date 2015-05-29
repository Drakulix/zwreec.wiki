```
S
    :   Passage               S
    |   Passage
    ;


Passage
    :   TokPassageName        TokTagStart               Tags                  TokTagEnd         PassageContent
    |   TokPassageName        PassageContent
    ;


Tags
    :   TokTag                Tags
    |   TokTag
    ;


PassageContent
    :   TokText               PassageContent
    |   Formatting            PassageContent
    |   TokFormatBullList     PassageContent
    |   TokFormatNumbList     PassageContent
    |   TokFormatHeading      PassageContent
    |   Link                  PassageContent
    |   Makro                 PassageContent
    |   Indent                PassageContent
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
    |   TokNewline            MonoContent
    |   ε
    ;


Link
    :   TokPassageLink        TokVarSetStart            ExpressionList              TokVarSetEnd
    |   TokPassageLink
    ;


Makro
    :   TokMakroSet           ExpressionList            TokMakroEnd
    |   TokMakroDisplay       ExpressionList            TokMakroEnd
    |   TokMakroIf            ExpressionList            TokMakroEnd                 PassageContent              TokMakroElse          TokMakroEnd                 PassageContent              TokMakroEndIf               TokMakroEnd
    |   TokMakroIf            ExpressionList            TokMakroEnd                 PassageContent              TokMakroElseIf        ExpressionList              TokMakroEnd                 PassageContent              TokMakroEndIf       TokMakroEnd
    |   TokMakroIf            ExpressionList            TokMakroEnd                 PassageContent              TokMakroEndIf         TokMakroEnd
    |   TokMakroPrint         ExpressionList            TokMakroEnd
    |   TokMakroSilently      TokMakroEnd               PassageContent              TokMakroEndSilently         TokMakroEnd
    |   TokMakroNoBr          TokMakroEnd               PassageContent              TokMakroEndNoBr             TokMakroEnd
    |   TokMakroVar           TokMakroEnd
    |   TokMakroStart
    ;


Indent
    :   TokFormatIndentBlock  PassageContent            TokFormatIndentBlock
    ;


ExpressionList
    :   Expression            TokSemiColon              ExpressionList
    |   Expression
    ;


Expression
    :   AssignVariable
    |   E
    ;


E
    :   T                     E'
    ;


E'
    :   TokCompOp(or)         T                         E'
    |   ε
    ;


T
    :   B                     T'
    ;


T'
    :   TokCompOp(and)        B                         T'
    |   ε
    ;


B
    :   F                     B'
    ;


B'
    :   TokCompOp(is)         F                         B'
    |   TokCompOp(==)         F                         B'
    |   TokCompOp(eq)         F                         B'
    |   TokCompOp(neq)        F                         B'
    |   TokCompOp(>)          F                         B'
    |   TokCompOp(gt)         F                         B'
    |   TokCompOp(>=)         F                         B'
    |   TokCompOp(gte)        F                         B'
    |   TokCompOp(<)          F                         B'
    |   TokCompOp(lt)         F                         B'
    |   TokCompOp(<=)         F                         B'
    |   TokCompOp(lte)        F                         B'
    |   ε
    ;


F
    :   G                     F'
    ;


F'
    :   TokNumOp(+)           G                         F'
    |   TokNumOp(-)           G                         F'
    |   ε
    ;

G
    :   H                     G'
    ;


G'
    :   TokNumOp(*)           H                         G'
    |   TokNumOp(/)           H                         G'
    |   TokNumOp(%)           H                         G'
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


Function
    :   TokFunction           Arguments                 TokArgsEnd
    |   TokFunction           TokArgsEnd
    ;


Arguments
    :   Expression            TokColon                  Arguments
    |   Expression
    ;


AssignVariable
    :   TokVariable           TokAssign                 E
    ;


DataType
    :   TokInt
    |   TokFloat
    |   TokString
    |   TokBool
    ;
```