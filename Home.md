# Tarea Cursores
## Primer Cursor:

```sql 
CREATE OR ALTER PROCEDURE RobarDinero
    @ID INT
AS
BEGIN
    DECLARE @SaldoActual DECIMAL(10,2);
    DECLARE @ID_Afectado INT;
    DECLARE cursorCuentas CURSOR FOR 
        SELECT ID FROM Cuentas WHERE ID <> @ID AND Saldo > 0;

    OPEN cursorCuentas;

    SELECT @SaldoActual = Saldo FROM Cuentas WHERE ID = @ID;

    BEGIN TRANSACTION;

    WHILE @SaldoActual < 0
    BEGIN
        FETCH NEXT FROM cursorCuentas INTO @ID_Afectado;
        IF @@FETCH_STATUS <> 0 
            BREAK;


        UPDATE Cuentas SET Saldo = Saldo - 1 WHERE ID = @ID_Afectado;
        UPDATE Cuentas SET Saldo = Saldo + 1 WHERE ID = @ID;

        SELECT @SaldoActual = Saldo FROM Cuentas WHERE ID = @ID;
    END;

    CLOSE cursorCuentas;
    DEALLOCATE cursorCuentas;

    COMMIT TRANSACTION;
END;
GO
```

## Segundo Cursor:

```sql

CREATE OR ALTER PROCEDURE ActualizarDeudores
AS
BEGIN
    DECLARE @ID INT, @Usuario VARCHAR(50);
    DECLARE cursorDeudores CURSOR FOR 
        SELECT ID, Usuario, Saldo FROM Cuentas;

    OPEN cursorDeudores;

    BEGIN TRANSACTION;

    FETCH NEXT FROM cursorDeudores INTO @ID, @Usuario;
    WHILE @@FETCH_STATUS = 0
    BEGIN
        IF (SELECT Saldo FROM Cuentas WHERE ID = @ID) < 0
        BEGIN
            IF NOT EXISTS (SELECT 1 FROM Deudores WHERE ID = @ID)
                INSERT INTO Deudores (ID, Usuario) VALUES (@ID, @Usuario);
        END
        ELSE
        BEGIN
            DELETE FROM Deudores WHERE ID = @ID;
        END;

        FETCH NEXT FROM cursorDeudores INTO @ID, @Usuario;
    END;

    CLOSE cursorDeudores;
    DEALLOCATE cursorDeudores;

    COMMIT TRANSACTION;
END;
GO
