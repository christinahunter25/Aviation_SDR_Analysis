```SQL
--Created a combined table of SDRs from 2021 through 2025.
CREATE TABLE SDR2021To2025 AS
	SELECT OperatorControlNumber, DifficultyDate, OperatorDesignator, SubmitterTypeCode, ReceivingRegionCode, JASCCode,
		NatureOfConditionA, NatureOfConditionB, NatureOfConditionC, PrecautionaryProcedureA, PrecautionaryProcedureB, PrecautionaryProcedureC,
		RegistryNNumber, AircraftMake, AircraftModel, AircraftSerialNumber, AircraftTotalTime, AircraftTotalCycles, EngineMake, EngineModel,
		PropellerMake, PropellerModel, PartMake, PartName, PartCondition, PartLocation, Discrepancy
		FROM SDR2021
	UNION ALL
	SELECT OperatorControlNumber, DifficultyDate, OperatorDesignator, SubmitterTypeCode, ReceivingRegionCode, JASCCode,
		NatureOfConditionA, NatureOfConditionB, NatureOfConditionC, PrecautionaryProcedureA, PrecautionaryProcedureB, PrecautionaryProcedureC,
		RegistryNNumber, AircraftMake, AircraftModel, AircraftSerialNumber, AircraftTotalTime, AircraftTotalCycles, EngineMake, EngineModel,
		PropellerMake, PropellerModel, PartMake, PartName, PartCondition, PartLocation, Discrepancy
		FROM SDR2022
	UNION ALL
	SELECT OperatorControlNumber, DifficultyDate, OperatorDesignator, SubmitterTypeCode, ReceivingRegionCode, JASCCode,
		NatureOfConditionA, NatureOfConditionB, NatureOfConditionC, PrecautionaryProcedureA, PrecautionaryProcedureB, PrecautionaryProcedureC,
		RegistryNNumber, AircraftMake, AircraftModel, AircraftSerialNumber, AircraftTotalTime, AircraftTotalCycles, EngineMake, EngineModel,
		PropellerMake, PropellerModel, PartMake, PartName, PartCondition, PartLocation, Discrepancy
		FROM SDR2023
	UNION ALL
	SELECT OperatorControlNumber, DifficultyDate, OperatorDesignator, SubmitterTypeCode, ReceivingRegionCode, JASCCode,
		NatureOfConditionA, NatureOfConditionB, NatureOfConditionC, PrecautionaryProcedureA, PrecautionaryProcedureB, PrecautionaryProcedureC,
		RegistryNNumber, AircraftMake, AircraftModel, AircraftSerialNumber, AircraftTotalTime, AircraftTotalCycles, EngineMake, EngineModel,
		PropellerMake, PropellerModel, PartMake, PartName, PartCondition, PartLocation, Discrepancy
		FROM SDR2024
	UNION ALL
	SELECT OperatorControlNumber, DifficultyDate, OperatorDesignator, SubmitterTypeCode, ReceivingRegionCode, JASCCode,
		NatureOfConditionA, NatureOfConditionB, NatureOfConditionC, PrecautionaryProcedureA, PrecautionaryProcedureB, PrecautionaryProcedureC,
		RegistryNNumber, AircraftMake, AircraftModel, AircraftSerialNumber, AircraftTotalTime, AircraftTotalCycles, EngineMake, EngineModel,
		PropellerMake, PropellerModel, PartMake, PartName, PartCondition, PartLocation, Discrepancy
		FROM SDR2025;

-- Updated OperatorDesignator column to say Unknown instead of NULL.
UPDATE SDR2021To2025
SET OperatorDesignator = 'Unknown'
WHERE OperatorDesignator IS NULL;
		
--Adding column to show Operator name instead of just the code.
ALTER TABLE SDR2021To2025
ADD COLUMN OperatorName TEXT;

UPDATE SDR2021To2025
SET OperatorName = a.Air_Operator_Name
FROM AirOperatorsLookUp AS a
WHERE SDR2021To2026.OperatorDesignator = a.DSGN_CODE;
		
--Used to test prior to execution		
SELECT s.OperatorDesignator, a.Air_Operator_Name AS Operator, s.SubmitterTypeCode, substr (s.DifficultyDate, 7) AS Year


CREATE TABLE DistinctManufacturers AS
Select MakeCodeList.MakeCode, a.ManufacturerName
FROM Aircraft_PartMakeLookUp a
RIGHT Join (
	SELECT AircraftMake AS MakeCode
	FROM SDR2021To2025
	WHERE AircraftMake IS NOT NULL
	UNION
	SELECT PartMake AS MakeCode
	FROM SDR2021To2025
	WHERE PartMake IS NOT NULL
	ORDER BY MakeCode) As MakeCodeList ON MakeCodeList.MakeCode = a.ManufacturerCode;

UPDATE DistinctManufacturers
SET ManufacturerName = 'No SDR Name Given'
WHERE ManufacturerName IS NULL;
	
Select *
FROM Aircraft_PartMakeLookUp
-- Returns 1590 ROWS

SELECT DISTINCT AircraftMake
FROM SDR2021To2025
ORDER BY AircraftMake
--Returns 109 Rows

SELECT DISTINCT PartMake
FROM SDR2021To2025
-- Returns 333 rows

FROM SDR2021To2025 s
LEFT JOIN AirOperatorsLookUp a on s.OperatorDesignator = a.DSGN_CODE;
```
