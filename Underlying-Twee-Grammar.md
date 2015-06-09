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
    |   Makro                 PassageContent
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
    |   TokNewline            MonoContent
    |   ε
    ;


Link
    :   TokPassageLink        Linkf
    ;


Linkf
    :   TokVarSetStart        ExpressionList            TokVarSetEnd
    |   ε
    ;


Makro
    :   TokMakroSet           ExpressionList            TokMakroEnd
    |   TokMakroDisplay       ExpressionList            TokMakroEnd
    |   TokMakroIf            ExpressionList            TokMakroEnd                 PassageContent              Makrof
    |   TokMakroPrint         ExpressionList            TokMakroEnd
    |   TokMakroSilently      TokMakroEnd               PassageContent              TokMakroEndSilently         TokMakroEnd
    |   TokMakroNoBr          TokMakroEnd               PassageContent              TokMakroEndNoBr             TokMakroEnd
    |   TokMakroVar           TokMakroEnd
    |   TokMakroStart
    ;


Makrof
    :   TokMakroElse          TokMakroEnd               PassageContent              TokMakroEndIf               TokMakroEnd
    |   TokMakroElseIf        ExpressionList            TokMakroEnd                 PassageContent              TokMakroEndIf       TokMakroEnd
    |   TokMakroEndIf         TokMakroEnd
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