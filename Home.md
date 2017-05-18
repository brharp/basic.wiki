Welcome to the basic wiki!

## Parse Tree
```````````
ifstmt = alloc_stmt(IfStmt);
ifstmt.child[0] = expression();

compile_to_c() {
 ...
 case IfStmt:
   printf("if(");
   compile_to_c(stmt.if.condition);
   printf(")");
   compile_to_c(stmt.if.consequent);
   break;
}
```````````