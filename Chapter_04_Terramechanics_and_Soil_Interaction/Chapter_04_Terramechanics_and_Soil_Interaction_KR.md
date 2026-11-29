**Volume 12. Terrain Conditions and Wheel Ground Mechanics**

# 04. Terramechanics and Soil Interaction

## 04.01 Soil Mechanics for Mobile Robots

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

토양역학(Soil Mechanics)은 이동 로봇(Mobile Robot)이 자연 지반(Natural Ground Surface)과 상호작용하는 방식을 이해하기 위한 물리적 기초를 제공한다. 단단한 산업용 바닥(Industrial Floor)과 달리 토양(Soil)은 입자 구성(Particle Composition), 수분(Moisture), 밀도(Density), 하중 이력(Loading History), 환경 조건(Environmental Conditions)에 따라 역학적 반응(Mechanical Response)이 달라지는 변형 가능한 재료(Deformable Material)이다. 따라서 토양 위를 주행하는 이동 로봇은 차량 동역학(Vehicle Dynamics)뿐 아니라 지반의 변화하는 역학적 특성(Mechanical Properties)도 고려해야 한다.

로봇 바퀴(Robot Wheel)와 토양 사이의 상호작용에는 수직 압축(Vertical Compression), 전단 변형(Shear Deformation), 입자 변위(Particle Displacement), 점진적 지반 파괴(Progressive Ground Failure) 등 여러 현상이 복합적으로 작용한다. 바퀴가 차량 중량(Vehicle Weight)을 지지하면 접촉 영역(Contact Region) 아래의 토양이 변형되면서 응력(Stress)이 재분배된다. 동시에 바퀴 회전(Wheel Rotation)은 추진력을 발생시키는 접선 방향 힘(Tangential Force)을 생성하지만, 미끄러짐(Slip), 바퀴 자국 형성(Rut Formation), 추가적인 에너지 손실(Energy Loss)을 유발할 수도 있다.

토양은 일반적으로 고체 입자(Solid Particles), 물(Water), 공기(Air)로 구성된 다상 재료(Multiphase Material)로 표현된다. 이러한 구성 요소의 상대적인 비율은 압축성(Compressibility), 투수성(Permeability), 변형 저항(Deformation Resistance)에 영향을 미친다. 건조한 입상 토양(Dry Granular Soil)은 포화된 점착성 토양(Saturated Cohesive Soil)과 서로 다른 거동을 보이며, 외형적으로 유사하더라도 역학적 특성은 크게 다를 수 있다. 따라서 시각적 외관(Visual Appearance)에만 의존하는 지형 분류(Terrain Classification)로는 바퀴형 로봇(Wheeled Robot)의 이동 성능(Mobility Performance)을 신뢰성 있게 판단하기 어렵다.

입도 분포(Particle Size Distribution)는 토양 거동(Soil Behavior)을 결정하는 중요한 특성이다. 모래(Sand)와 자갈(Gravel) 같은 조립질 재료(Coarse-Grained Material)는 주로 입자 사이의 마찰 접촉(Frictional Contact)을 통해 하중을 전달한다. 반면 점토(Clay) 같은 세립질 재료(Fine-Grained Material)는 점착력(Cohesion)과 함수량(Water Content)의 영향을 추가로 받는다. 혼합 토양(Mixed Soil)은 입도 구성(Grading), 다짐(Compaction), 환경 노출(Environmental Exposure)에 따라 이러한 특성이 결합되어 다양한 바퀴-지반 반응(Wheel-Ground Response)을 나타낸다.

토양 밀도(Soil Density)는 단위 부피에 포함된 물질의 질량을 나타내며, 바퀴 침투(Wheel Penetration)에 대한 저항에 큰 영향을 미친다. 느슨한 토양(Loose Soil)은 일반적으로 하중을 받으면 입자 재배열(Particle Rearrangement)과 변형이 크게 발생하는 반면, 조밀하게 다져진 토양(Dense Compacted Soil)은 상대적으로 높은 지지력을 제공한다. 그러나 밀도만으로 이동 성능을 결정할 수는 없다. 입자 형상(Particle Shape), 수분, 응력 이력(Stress History), 토양 구조(Soil Structure)도 가해진 압력과 변형 사이의 관계에 영향을 미치기 때문이다.

함수량(Moisture Content)은 간극수압(Pore Pressure), 모세관력(Capillary Force), 입자 간 상호작용(Interparticle Interaction)을 변화시켜 토양의 역학적 거동을 수정한다. 일부 입상 토양에서는 소량의 수분이 겉보기 점착력(Apparent Cohesion)을 증가시킬 수 있지만, 과도한 수분은 유효응력(Effective Stress)과 지지 강도(Bearing Strength)를 감소시킬 수 있다. 이동 로봇에서는 이러한 변화로 인해 이전에 통과할 수 있었던 경로가 과도한 침하(Sinkage), 불안정한 견인력(Traction), 바퀴 고착(Wheel Entrapment)이 발생하는 위험 구역으로 바뀔 수 있다.

유효응력(Effective Stress)은 포화 지반(Saturated Ground)의 변형과 전단 저항(Shear Resistance)을 지배하는 핵심 개념이다. 전응력(Total Stress)은 전체적으로 작용하는 하중을 나타내며, 간극수압(Pore-Water Pressure)은 유체가 부담하는 응력에 해당한다. 토양 골격(Soil Skeleton)이 지지하는 유효응력은 적절한 포화 토양 조건에서 전수직응력(Total Normal Stress)과 간극수압의 차이로 표현된다. 이 관계는 수분 변화가 지반 강도와 바퀴 지지 능력에 영향을 미치는 이유를 설명하는 기초가 된다.

토양 전단강도(Soil Shear Strength)는 잠재적인 파괴면(Failure Surface)을 따라 상대 운동이 발생할 때 지반이 제공할 수 있는 최대 저항을 결정한다. 널리 사용되는 모어-쿨롱 관계(Mohr-Coulomb Relationship)는 전단강도를 점착력(Cohesion), 유효수직응력(Effective Normal Stress), 내부마찰각(Internal Friction Angle)의 함수로 표현한다. 이러한 매개변수(Parameter)는 구동 바퀴(Driven Wheel)가 다져진 지반에서는 충분한 견인력을 생성하지만, 약하거나 교란된 토양에서는 지속적인 헛바퀴 회전(Wheel Spinning)을 경험하는 이유를 설명한다.

점착력(Cohesion)은 모어-쿨롱 모델(Mohr-Coulomb Model)에서 유효수직응력에 직접 비례하지 않는 전단 저항 성분을 의미한다. 마찰 저항(Frictional Resistance)은 수직 하중(Normal Load)이 증가할수록 커지며 토양의 내부마찰각에 영향을 받는다. 이러한 두 메커니즘(Mechanism)의 상대적 중요성은 토양 종류에 따라 달라진다. 엔지니어는 토양 자체의 전단강도와 타이어-토양 계면 거동(Tire-Soil Interface Behavior)을 구분해야 한다. 두 현상이 반드시 동일한 견인 한계(Traction Limit)를 형성하는 것은 아니기 때문이다.

지지력(Bearing Capacity)은 토양이 허용할 수 없는 변형이나 전단 파괴(Shear Failure) 없이 외부 하중을 지지하는 능력을 의미한다. 바퀴가 약한 지반에 집중 압력(Concentrated Pressure)을 가하면 하부 토양이 압축되거나 측면으로 유동하고, 국부적인 파괴 영역(Local Failure Zone)이 형성될 수 있다. 이로 인해 발생하는 침하(Sinkage)는 바퀴 접촉 형상(Contact Geometry)을 변화시키고 전진 저항(Forward Resistance)을 증가시켜 로봇이 의도한 주행 궤적(Trajectory)을 유지하는 능력을 감소시킬 수 있다.

각 바퀴에 작용하는 수직 하중(Vertical Load)은 차량 총질량(Total Vehicle Mass), 적재물 분포(Payload Distribution), 차체 형상(Chassis Geometry), 현가장치 거동(Suspension Behavior)에 따라 결정된다. 불규칙한 지형(Uneven Terrain)에서는 개별 바퀴 하중이 공칭 정적 하중(Nominal Static Load)과 크게 달라질 수 있다. 하중이 집중된 바퀴는 연약 지반에 더 깊이 침투하고, 하중이 작은 바퀴는 유효 견인력을 잃을 수 있다. 따라서 정확한 이동 성능 평가는 모든 바퀴가 동일한 하중을 지지한다고 가정하기보다 하중 재분배(Load Redistribution)를 고려해야 한다.

토양 압축성(Soil Compressibility)은 가해진 응력과 체적 변화(Volume Change) 또는 변형 사이의 관계를 나타낸다. 바퀴 하중 아래에서 압축은 입자 재배열, 간극 유체 이동(Pore-Fluid Movement), 토양 구조 변화 등을 수반할 수 있다. 일부 변형은 하중 제거 후 회복되지만 다른 변형은 영구적으로 남는다. 따라서 로봇이 동일한 경로를 반복 통과하면 토양 상태와 하중 강도에 따라 다져진 주행 흔적(Compacted Track)이나 점점 깊어지는 바퀴 자국(Deepening Rut)이 형성될 수 있다.

토양의 역학적 반응은 하중 속도(Loading Rate)와 작용 시간(Duration)의 영향도 받는다. 특히 포화된 세립질 토양에서는 빠르게 가해지는 하중이 천천히 작용하는 하중과 다른 응력 및 변형 거동을 나타낼 수 있다. 따라서 바퀴 속도(Wheel Speed), 접촉 시간(Contact Duration), 반복 하중 주기(Repeated Loading Cycle)는 지반 반응에 영향을 미친다. 이러한 특성은 느리게 이동하는 점검 로봇(Inspection Robot)과 상대적으로 빠른 실외 자율주행 차량(Outdoor Autonomous Vehicle)의 성능을 비교할 때 중요하다.

바퀴에 의한 토양 변형(Soil Deformation)은 본질적으로 3차원적(Three-Dimensional)이다. 단순화된 모델은 수직 압력(Vertical Pressure)과 종방향 전단(Longitudinal Shear)을 분리하여 다루지만, 실제 바퀴 접촉에서는 수직응력(Normal Stress), 종방향 응력(Longitudinal Stress), 횡방향 응력(Lateral Stress)이 결합된다. 토양은 바퀴 주변에서 전후좌우 또는 아래쪽으로 이동할 수 있다. 선회 동작(Turning Maneuver)은 추가적인 횡방향 변위를 발생시키므로 다륜 로봇(Multiwheel Robot)에서는 조향 저항(Steering Resistance)과 지반 교란(Terrain Disturbance)을 중요하게 고려해야 한다.

바퀴와 변형 가능한 토양 사이의 접촉 영역(Contact Region)은 바퀴가 지표면으로 침투하면서 계속 변화한다. 침하가 증가하면 일반적으로 접촉 길이(Contact Length), 압력 분포(Pressure Distribution), 토양 변위 형태(Soil Displacement Pattern)가 달라진다. 바퀴 직경(Wheel Diameter), 폭(Wheel Width), 타이어 유연성(Tire Compliance), 트레드 형상(Tread Geometry)은 이러한 과정에 영향을 미친다. 최종적인 접촉 조건은 차량이 과도한 지반 변형 없이 바퀴 토크(Wheel Torque)를 유효한 전진 운동(Forward Motion)으로 얼마나 효율적으로 변환하는지를 결정한다.

구동 바퀴 아래의 토양 파괴(Soil Failure)는 요구되는 전단력(Shear Demand)이 지반의 가용 저항(Available Resistance)을 초과할 때 발생할 수 있다. 이러한 조건에서 모터 토크(Motor Torque)를 추가로 증가시키면 유효 추진력보다 바퀴 미끄러짐(Wheel Slip)이 증가할 수 있다. 지속적인 헛바퀴 회전은 토양 구조를 교란하고 지지력을 감소시키며 바퀴 자국을 더욱 깊게 만든다. 이는 최대 모터 토크(Maximum Motor Torque)가 변형 가능한 지형에서 최대 이동 성능(Maximum Mobility Performance)을 반드시 의미하지는 않는다는 사실을 보여준다.

반복적인 바퀴 통과(Repeated Wheel Passage)는 토양 상호작용에 또 다른 중요한 영향을 미친다. 앞바퀴(Front Wheel)는 뒤따르는 바퀴가 접촉할 지반을 다지거나 교란하여 유효한 주행 조건을 변화시킬 수 있다. 따라서 4륜 차량(Four-Wheel Vehicle)과 6륜 차량(Six-Wheel Vehicle)에서는 뒷바퀴(Rear Wheel)가 앞바퀴와 서로 다른 토양 특성을 경험할 수 있다. 이러한 상호작용이 이동 성능을 향상시키는지 감소시키는지는 초기 토양 상태(Initial Soil Condition)와 변형 메커니즘(Deformation Mechanism)에 따라 달라진다.

토양 불균질성(Soil Heterogeneity)은 실외 로봇 성능에 상당한 불확실성(Uncertainty)을 발생시킨다. 하나의 경로에도 다져진 구간(Compacted Patch), 느슨한 퇴적층(Loose Deposit), 매설된 돌(Buried Stone), 수분 구배(Moisture Gradient), 국부적인 연약 구역(Weak Zone)이 존재할 수 있다. 한 지점에서 측정한 값이 인접 지반을 대표하지 못할 수도 있다. 따라서 이동 성능 모델(Mobility Model)은 토양 매개변수를 공간적으로 변화하는 값(Spatially Variable Quantity)으로 취급하고, 신뢰할 수 있는 지형 특성 정보가 부족할 때는 보수적인 안전 여유(Conservative Margin)를 적용해야 한다.

실험실 토양 시험(Laboratory Soil Testing)은 이동 로봇에 필요한 토양 특성을 통제된 조건에서 평가하는 방법을 제공한다. 일반적인 측정 항목에는 함수량, 입도 분포, 밀도, 전단강도, 관입 저항(Penetration Resistance)이 포함된다. 현장 조사(Field Investigation)는 자연적인 다짐 상태, 지층 구조(Layering), 환경적 변동(Environmental Variation)을 반영하여 실험실 결과를 보완한다. 각 측정의 유용성은 시험 하중 조건(Loading Condition)이 실제 로봇 바퀴가 가하는 조건과 얼마나 유사한지에 따라 결정된다.

콘 관입 측정(Cone Penetration Measurement)은 지반 저항(Ground Resistance)을 평가하는 실용적인 지표를 제공하지만, 해석 결과는 탐침 형상(Probe Geometry), 관입 속도(Penetration Rate), 토양 종류, 보정(Calibration)에 따라 달라진다. 이러한 측정은 지형 위치별 특성을 비교하고 연약 구역을 식별하는 데 유용하다. 그러나 관입 시험과 바퀴 시험은 응력장(Stress Field)과 변형 메커니즘이 상당히 다르므로 관입 저항을 바퀴 견인력이나 침하 시험의 보편적인 대체 지표로 취급해서는 안 된다.

공학적 토양 모델(Engineering Soil Model)은 복잡한 재료 거동을 해석과 시뮬레이션(Simulation)에 적합한 관계식으로 단순화한다. 이러한 모델은 실험적으로 식별된 매개변수를 이용하여 압력-침하 거동(Pressure-Sinkage Behavior), 전단 변위(Shear Displacement), 토양 파괴를 설명할 수 있다. 예측 정확도(Predictive Accuracy)는 보정 과정에서 사용한 토양 조건, 바퀴 형상, 하중 영역(Loading Regime)에 따라 달라진다. 검증된 조건을 벗어나 매개변수를 외삽(Extrapolation)하면 견인력과 이동 성능에 대한 잘못된 예측이 발생할 수 있다.

소형 이동 로봇(Small Mobile Robot)에서는 기존 지반역학(Terramechanics)의 가정을 특히 주의해서 적용해야 한다. 작은 바퀴는 개별 돌, 뿌리, 다져진 지층, 토양 덩어리(Soil Aggregate)와 상호작용할 수 있으며, 이러한 요소의 크기가 바퀴 크기에 비해 상당한 비율을 차지할 수 있다. 그 결과 대형 차량을 대상으로 개발된 연속체 기반 예측(Continuum-Based Prediction)과 다른 거동이 나타날 수 있다. 따라서 기하학적 축척(Geometric Scaling)은 바퀴 직경뿐 아니라 토양 입자 크기와 접촉역학(Contact Mechanics)을 함께 고려해야 한다.

토양역학은 에너지 소비(Energy Consumption)와 임무 지속시간(Mission Endurance)에도 영향을 미친다. 에너지는 일반적인 구름 저항(Rolling Resistance)을 극복하는 데 사용될 뿐 아니라 토양 다짐(Soil Compaction), 재료 변위(Material Displacement), 비효율적인 바퀴 미끄러짐에도 소비된다. 이러한 손실은 연약 지형(Soft Terrain)에서 크게 증가할 수 있다. 따라서 배터리 용량(Battery Capacity), 모터 용량 선정(Motor Sizing), 열관리(Thermal Management), 임무 계획(Mission Planning)은 포장도로 성능 데이터에만 의존하지 않고 지형에 따른 기계적 저항(Mechanical Resistance)을 반영해야 한다.

신뢰성 있는 공학적 작업 절차(Engineering Workflow)는 토양 특성 평가(Soil Characterization), 바퀴-지반 실험(Wheel-Ground Experiment), 차량 수준 검증(Vehicle-Level Validation)을 연결한다. 토양 시료와 현장 측정은 초기 매개변수 추정값을 제공하고, 통제된 바퀴 시험(Controlled Wheel Test)은 접촉 거동을 확인하며, 완성 차량 시험(Full-Vehicle Trial)은 하중, 조향, 현가장치, 추진 시스템 사이의 상호작용을 평가한다. 예측값과 측정된 침하, 미끄러짐, 견인력, 전력 소비를 비교하면 모델을 개선하고 적용 한계를 식별할 수 있다.

궁극적으로 토양역학은 이동 로봇이 변형 가능한 지반을 안전하고 효율적으로 통과할 수 있는지를 평가하는 물리적 기반을 확립한다. 그 원리는 압력-침하 모델링(Pressure-Sinkage Modeling), 전단 변형 해석(Shear Deformation Analysis), 바퀴-토양 상호작용 이론(Wheel-Soil Interaction Theory), 지형 의존적 성능 예측(Terrain-Dependent Performance Prediction)을 뒷받침한다. 효과적인 적용을 위해서는 재료 특성(Material Properties), 바퀴 형상, 차량 하중, 환경 변동성(Environmental Variability), 실험적 근거(Experimental Evidence)를 일관된 이동성 공학 체계(Mobility Engineering Framework)로 통합해야 한다.

## 04.02 Bekker Pressure Sinkage Model

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

베커 압력-침하 모델(Bekker Pressure-Sinkage Model)은 변형 가능한 토양(Deformable Soil)이 수직 하중(Vertical Loading)에 어떻게 반응하는지를 설명하는 지반역학(Terramechanics)의 기본적인 수학적 모델이다. 이 모델은 접촉면(Contacting Surface)에 가해지는 압력(Pressure)과 그에 따른 관입 깊이(Penetration Depth) 사이의 경험적 관계(Empirical Relationship)를 정의한다. 이동 로봇(Mobile Robot)에서는 바퀴 침하(Wheel Sinkage), 지반 지지 능력(Ground Support Capability), 연약 지형(Soft Terrain) 주행 시 발생하는 저항을 추정하기 위한 기초를 제공한다.

이 모델은 변형 가능한 지반에서 차량 이동성(Vehicle Mobility)을 연구한 실험적 조사(Experimental Investigation)에서 발전하였다. 핵심 가정은 토양 압력(Soil Pressure)을 침하량(Sinkage)의 멱함수(Power-Law Function)로 표현할 수 있다는 것이다. 이러한 접근법은 복잡한 토양 변형(Soil Deformation)을 소수의 측정 가능한 매개변수(Parameter)로 단순화한다. 따라서 엔지니어는 완전한 3차원 토양 시뮬레이션(Three-Dimensional Soil Simulation) 없이도 바퀴 형상(Wheel Geometry)과 차량 하중(Vehicle Load)이 지반 관입(Ground Penetration)에 미치는 영향을 평가할 수 있다.

고전적인 베커 방정식(Classical Bekker Equation)은 p = (kc/b + kφ)z\^n으로 표현된다. 여기서 p는 수직 압력(Normal Pressure), z는 침하 깊이(Sinkage Depth), b는 보정(Calibration)에 사용되는 직사각형 압력판(Rectangular Pressure Plate)의 작은 쪽 특성 치수(Characteristic Dimension)를 의미한다. kc는 점착성 변형 계수(Cohesive Deformation Modulus), kφ는 마찰성 변형 계수(Frictional Deformation Modulus), n은 침하 지수(Sinkage Exponent)이다. 이러한 매개변수는 특정 관입 깊이를 발생시키는 데 필요한 압력을 특성화한다.

점착성 변형 계수(kc)와 마찰성 변형 계수(kφ)는 토양의 점착력(Cohesion)과 내부마찰각(Internal Friction Angle)을 직접 측정한 값이 아니라 경험적 압력-침하 계수(Empirical Pressure-Sinkage Coefficient)이다. 이들의 값은 토양 상태(Soil Condition)와 보정 절차(Calibration Procedure)에 따라 달라진다. 침하 지수(n)는 압력과 관입 깊이 사이의 비선형 관계(Nonlinear Relationship)를 제어한다. 매개변수들이 서로 결합되어 있으므로 물리적 해석(Physical Interpretation)은 매개변수를 식별한 실험 조건과 일관성을 유지해야 한다.

특성 치수(b)는 베커 모델(Bekker Model)에 기하학적 의존성(Geometric Dependence)을 도입한다. 원래의 압력판 기반 해석(Plate-Based Interpretation)에서는 하중이 작용하는 표면의 폭이 달라지면 동일한 침하량을 발생시키는 데 필요한 압력도 달라진다. 이러한 특성은 좁은 바퀴(Narrow Wheel)와 넓은 바퀴(Wide Wheel)를 비교할 때 중요하다. 그러나 압력판 방정식을 곡면 바퀴 접촉(Curved Wheel Contact)에 직접 적용하려면 추가적인 기하학적 가정(Geometric Assumption)이 필요하며, 이를 타이어-토양 상호작용(Tire-Soil Interaction)의 정확한 표현으로 간주해서는 안 된다.

침하 지수(Sinkage Exponent) n은 접촉면이 토양으로 침투할 때 압력이 얼마나 빠르게 증가하는지를 결정한다. n이 1이면 모델 계수가 일정할 때 압력-침하 관계(Pressure-Sinkage Relationship)는 선형(Linear)이 된다. n이 1보다 크거나 작으면 서로 다른 비선형 반응(Nonlinear Response)이 나타난다. 이 지수는 실험적으로 결정해야 하며, 광범위한 지형 분류(Terrain Classification)만으로 지정해서는 안 된다. 토양 준비 상태, 수분, 밀도, 하중 이력(Loading History)이 측정된 거동을 변화시킬 수 있기 때문이다.

매개변수 식별(Parameter Identification)은 일반적으로 통제된 압력판 관입 시험(Plate Penetration Experiment)으로 시작한다. 알려진 치수의 압력판을 준비된 토양에 압입하면서 가해진 힘(Applied Force)과 관입 깊이(Penetration Depth)를 기록한다. 측정된 힘을 하중 작용 면적(Loaded Area)으로 나누면 평균 접촉 압력(Average Contact Pressure)을 얻을 수 있다. 여러 압력판 폭을 이용한 시험은 kc와 kφ에 관련된 기하학적 기여를 분리하는 데 도움이 되며, 회귀 분석(Regression Method)을 통해 실험 압력-침하 곡선에서 침하 지수를 추정한다.

신뢰성 있는 보정(Reliable Calibration)을 위해서는 토양 준비와 시험 조건을 주의 깊게 통제해야 한다. 초기 밀도(Initial Density), 함수량(Moisture Content), 입자 분포(Particle Distribution), 관입 속도(Penetration Speed), 이전 하중(Previous Loading)은 모두 측정 결과에 영향을 미칠 수 있다. 반복 시험(Repeated Test)에서는 이러한 변수를 기록하고 실험 변동성(Experimental Variability)을 정량화해야 한다. 하나의 준비된 토양 시료(Soil Sample)에서 얻은 매개변수를 전체 실외 운영 환경(Outdoor Operating Environment)의 대표값으로 자동 적용해서는 안 된다.

베커 방정식(Bekker Equation)은 매개변수와 특성 폭(Characteristic Width)이 주어졌을 때 알려진 압력으로부터 침하량을 추정하도록 변형할 수 있다. 그 결과는 z = [p/(kc/b + kφ)]\^(1/n)으로 표현된다. 이러한 역관계(Inverse Relationship)는 단순화된 하중 조건(Simplified Loading Condition)에서 수직 관입(Vertical Penetration)을 예비적으로 추정하는 데 유용하다. 그러나 실제 바퀴 침하(Actual Wheel Sinkage)는 불균일한 접촉 압력 분포(Nonuniform Contact Pressure Distribution)와 변화하는 바퀴-토양 접촉면 형상(Wheel-Soil Interface Geometry)에 따라 달라진다.

강체 바퀴(Rigid Wheel)의 경우 바퀴가 지반으로 침투하면서 접촉 형상(Contact Geometry)이 지속적으로 변화한다. 바퀴 반경(Wheel Radius), 침하 깊이(Sinkage Depth), 접촉각(Contact Angle)은 토양이 수직 하중을 지지하는 영역을 결정한다. 압력-침하 관계는 접촉 영역(Contact Region)의 각도 위치(Angular Position)에 따라 국부 토양 관입(Local Soil Penetration)을 계산하는 방식으로 바퀴 모델에 통합할 수 있다. 이렇게 얻은 압력 분포를 적분(Integration)하면 수직 지지력(Vertical Supporting Force)을 추정할 수 있다.

바퀴가 지지하는 수직 하중(Normal Load)은 토양 접촉력(Soil Contact Force)의 수직 성분과 평형(Equilibrium)을 이루어야 한다. 단순화된 강체 바퀴 모델(Simplified Rigid-Wheel Model)에서는 바퀴 폭과 국부 표면 방향(Local Surface Orientation)을 고려하여 바퀴-토양 접촉 영역의 수직응력(Normal Stress)을 적분한다. 계산된 지지력(Support Force)을 실제 바퀴 하중과 비교하고 평형이 성립할 때까지 침하량을 조정한다. 이러한 과정은 경험적 토양 거동(Empirical Soil Behavior)을 차량 하중과 연결한다.

베커 모델은 토양 다짐 저항(Soil Compaction Resistance)을 추정하는 데에도 기여한다. 바퀴가 전진하면서 지반을 압축하고 변위시키는 과정에서 기계적 일(Mechanical Work)이 발생한다. 단순화된 균일 압력판 해석(Uniform-Pressure Plate Interpretation)에서는 관입에 따른 단위 면적당 일(Work per Unit Area)을 압력을 침하량에 대해 적분하여 구한다. 이러한 관계는 지형 변형 손실(Terrain Deformation Loss)을 추정하는 에너지 기반(Energetic Basis)을 제공하지만, 구름 바퀴(Rolling Wheel)에 적용하려면 추가적인 가정이 필요하다.

바퀴 폭(Wheel Width)은 접촉 형상과 수직 하중 분포(Vertical Load Distribution)를 통해 침하량에 영향을 미친다. 폭을 증가시키면 동일한 하중에서 평균 지반 압력(Average Ground Pressure)을 낮출 수 있지만, 실제 개선 정도는 토양 반응(Soil Response), 바퀴 반경, 타이어 구조(Tire Construction), 접촉 형상(Contact Shape)에 따라 달라진다. 베커 모델은 이러한 관계를 분석하는 체계를 제공한다. 다만 폭 매개변수(Width Parameter)는 보정 형상(Calibration Geometry)과 선택한 바퀴 접촉 모델(Wheel-Contact Formulation)에 일관되게 적용해야 한다.

바퀴 직경(Wheel Diameter)은 기본 압력판 방정식(Basic Plate Equation)에 명시적으로 포함되지 않는 또 다른 중요한 기하학적 영향을 제공한다. 큰 바퀴(Larger Wheel)는 동일한 관입 깊이에서 작은 바퀴보다 일반적으로 다른 접촉 길이(Contact Length)와 진입각(Entry Angle)을 형성한다. 베커 압력-침하 거동을 바퀴 형상과 결합하면 이러한 차이가 예측 지지력(Predicted Support Force)과 구름 저항(Rolling Resistance)에 영향을 미친다. 따라서 직경 비교에는 압력판 방정식에 단순히 값을 대입하는 것이 아니라 완전한 접촉 모델(Contact Model)이 필요하다.

이 모델은 모래(Sand), 느슨한 토양(Loose Soil), 기타 변형 가능한 표면(Deformable Surface)에서 운행하는 바퀴형 로봇(Wheeled Robot)의 예비 평가(Preliminary Evaluation)에 특히 유용하다. 엔지니어는 후보 바퀴 치수(Candidate Wheel Dimension)를 비교하고 잠재적인 침하량을 추정하며, 이동성 문제(Mobility Difficulty)를 발생시킬 수 있는 적재 하중(Payload)과 지반 강도(Terrain Strength)의 조합을 식별할 수 있다. 이러한 계산은 초기 설계 결정(Early Design Decision)을 지원하지만, 대표적인 바퀴 및 차량 시험으로 검증되기 전까지는 공학적 추정값(Engineering Estimate)으로 취급해야 한다.

베커 관계(Bekker Relationship)는 수직 하중 거동(Normal Loading Behavior)을 설명하지만 추진에 필요한 접선 방향 힘(Tangential Force)을 독립적으로 예측하지는 않는다. 바퀴 견인력(Wheel Traction)은 전단강도(Shear Strength), 전단 변위(Shear Displacement), 미끄러짐(Slip), 접촉 조건(Contact Condition)에 따라 결정된다. 따라서 실제 지반역학 모델(Terramechanics Model)은 압력-침하 관계를 야노시-하나모토 모델(Janosi-Hanamoto Model)과 같은 전단 변형 관계(Shear-Deformation Relationship)와 결합하여 변형 지반에서의 견인력(Drawbar Pull), 구동 토크(Driving Torque), 견인 효율(Traction Efficiency)을 추정한다.

경험적 모델(Empirical Model)의 특성으로 인해 여러 한계가 존재한다. 이 모델은 입자 규모 거동(Particle-Scale Behavior), 상세한 토양 층상 구조(Soil Layering), 과도 간극수압(Transient Pore-Water Pressure), 복잡한 3차원 파괴 메커니즘(Three-Dimensional Failure Mechanism)을 명시적으로 해석하지 않는다. 반복 하중이나 상당한 토양 교란(Soil Disturbance) 이후에는 매개변수가 변할 수도 있다. 특히 국부 지지력 파괴(Localized Bearing Failure)에 가까운 조건에서는 보정 실험과 실제 운행 조건이 크게 다를 경우 예측 신뢰성이 감소한다.

소형 이동 로봇(Small Mobile Robot)은 바퀴 치수가 토양 덩어리(Soil Aggregate), 돌(Stone), 표면 불규칙성(Surface Irregularity)의 특성 크기와 비슷해질 수 있어 추가적인 문제를 가진다. 이러한 조건에서는 토양을 연속적인 변형 매질(Continuous Deformable Medium)로 가정하는 것이 실제 거동을 충분히 대표하지 못할 수 있다. 작은 접촉 영역은 뚜렷한 국부 응력 집중(Local Stress Concentration)을 발생시킬 수도 있다. 따라서 비교적 큰 압력판으로 보정한 매개변수가 초소형 로봇 바퀴(Miniature Robotic Wheel)의 침하 거동을 정확하게 예측하지 못할 수 있다.

동적 운행(Dynamic Operation)은 베커 모델에서 일반적으로 사용하는 준정적 가정(Quasi-Static Assumption)을 넘어서는 영향을 발생시킨다. 바퀴 속도(Wheel Speed), 충격 하중(Impact Loading), 현가장치 운동(Suspension Motion), 수직 하중의 급격한 변화는 차량과 지반 사이의 상호작용을 변화시킬 수 있다. 포화 토양(Saturated Soil)에서는 간극 유체 이동(Pore-Fluid Movement)과 관련된 속도 의존적 거동(Rate-Dependent Behavior)도 나타날 수 있다. 따라서 동적 이동성 해석(Dynamic Mobility Analysis)은 경험적 압력-침하 관계와 과도 현상(Transient Effect)을 설명하기 위한 추가 모델을 구분해야 한다.

수치 구현(Numerical Implementation)에서는 일반적으로 바퀴-토양 접촉 영역을 작은 각도 요소(Angular Element) 또는 공간 요소(Spatial Element)로 이산화(Discretization)한다. 각 요소의 국부 관입 깊이(Local Penetration Depth)를 계산하고, 보정된 압력-침하 관계를 이용하여 수직응력을 추정한다. 이후 힘을 적분하여 바퀴 지지력(Wheel Support)과 변형 저항(Deformation Resistance)을 계산한다. 안정적이고 물리적으로 의미 있는 예측을 위해서는 수치 해상도(Numerical Resolution), 접촉 경계 가정(Contact Boundary Assumption), 매개변수 불확실성(Parameter Uncertainty)을 평가해야 한다.

모델 검증(Model Validation)은 대표적인 바퀴-토양 실험(Wheel-Soil Experiment)의 측정값과 예측값을 비교하는 방식으로 수행한다. 유용한 관측 항목에는 바퀴 침하(Wheel Sinkage), 수직 하중(Normal Load), 접촉 형상(Contact Geometry), 구름 저항(Rolling Resistance), 토양 표면 형상 변화(Soil Surface Profile Change)가 포함된다. 여러 하중과 바퀴 치수에 걸친 시험은 보정된 매개변수의 전이 가능성(Transferability)을 판단하는 데 도움이 된다. 예측값과 측정값의 차이는 부적절한 가정, 일관되지 않은 보정, 모델 적용 범위를 벗어난 지형 거동을 드러낼 수 있다.

자연환경(Natural Environment)에 모델을 적용할 때는 불확실성 분석(Uncertainty Analysis)이 필수적이다. 토양 특성(Soil Properties)은 짧은 거리에서도 변할 수 있으며, 매개변수 추정값(Parameter Estimate)에는 상당한 실험 오차(Experimental Error)가 포함될 수 있다. 엔지니어는 하나의 결정론적 결과(Deterministic Result)에 의존하기보다 여러 가능한 매개변수 조합을 평가하여 예측 침하량(Predicted Sinkage)의 범위를 구할 수 있다. 이러한 범위는 보수적인 바퀴 크기 선정(Wheel Sizing), 적재 하중 제한(Payload Restriction), 경로 선택(Route Selection), 지형 의존적 운용 한계(Terrain-Dependent Operational Limit)를 설정하는 데 활용된다.

이동 로봇 공학(Mobile Robot Engineering)에서 베커 압력-침하 모델은 측정 가능한 토양 특성과 기계적 이동성 설계(Mechanical Mobility Design)를 연결하는 역할을 한다. 이 모델은 실험적 관입 거동(Experimental Penetration Behavior)을 바퀴 형상, 차량 하중, 지반 지지력 분석(Ground Support Analysis)에 활용할 수 있는 추정값으로 변환한다. 전단 모델(Shear Model), 현실적인 접촉 형상(Realistic Contact Geometry), 불확실성 평가(Uncertainty Assessment), 현장 검증(Field Validation)을 함께 적용할 때 변형 가능한 지형에서 바퀴 성능(Wheel Performance)을 신뢰성 있게 이해하는 데 가장 큰 가치를 제공한다.

## 04.03 Janosi Hanamoto Shear Deformation Model

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

야노시-하나모토 전단 변형 모델(Janosi-Hanamoto Shear Deformation Model)은 바퀴(Wheel)와 이를 지지하는 지반(Supporting Ground) 사이에서 상대 변위(Relative Displacement)가 발생할 때 토양(Soil)이 전단응력(Shear Stress)을 형성하는 과정을 설명하는 지반역학(Terramechanics)의 기본 모델이다. 압력-침하 모델(Pressure-Sinkage Model)이 토양의 수직 변형(Vertical Soil Deformation)을 설명하는 반면, 야노시-하나모토 관계(Janosi-Hanamoto Relationship)는 접선 방향 저항(Tangential Resistance)이 발현되는 과정을 설명한다. 이러한 구분은 변형 가능한 지형(Deformable Terrain)에서 이동 로봇(Mobile Robot)의 견인력(Traction), 바퀴 미끄러짐(Wheel Slip), 추진 효율(Propulsion Efficiency)을 예측하는 데 필수적이다.

이 모델은 접촉면(Contacting Surface)이 주변 토양에 대해 상대적으로 이동할 때 토양 전단 저항(Soil Shear Resistance)이 점진적으로 발달하는 현상을 표현한다. 전단 변위(Shear Displacement)가 작을 때는 발현된 전단응력이 가용 전단강도(Available Shear Strength)보다 낮게 유지된다. 변위가 증가하면 전단응력은 토양 특성(Soil Properties)과 수직 하중(Normal Loading)에 의해 결정되는 한계값(Limiting Value)에 접근한다. 이러한 거동은 견인력이 즉시 발생하는 것이 아니라 토양 변형을 통해 점진적으로 형성된다는 바퀴-토양 상호작용(Wheel-Soil Interaction)의 중요한 특성을 나타낸다.

고전적인 야노시-하나모토 관계(Classical Janosi-Hanamoto Relationship)는 τ = τmax[1 − exp(−j/K)]로 표현된다. 여기서 τ는 발현된 전단응력(Mobilized Shear Stress), τmax는 한계 전단강도(Limiting Shear Strength), j는 전단 변위(Shear Displacement), K는 전단 변형 계수(Shear Deformation Modulus) 또는 특성 전단 변위 매개변수(Characteristic Shear Displacement Parameter)를 의미한다. 이 방정식은 발현된 저항이 지수함수적(Exponential)으로 증가하면서 점근적 한계(Asymptotic Limit)에 접근하는 과정을 설명한다. 매개변수는 대표적인 토양 및 하중 조건에서 식별해야 한다.

한계 전단강도(Limiting Shear Strength)는 일반적으로 모어-쿨롱 관계(Mohr-Coulomb Relationship)를 이용하여 τmax = c + σtanφ로 표현한다. 여기서 c는 토양 점착력(Soil Cohesion), σ는 채택한 토양 모델에서의 유효수직응력(Effective Normal Stress), φ는 내부마찰각(Internal Friction Angle)을 의미한다. 두 관계식을 결합하면 τ = (c + σtanφ)[1 − exp(−j/K)]가 된다. 이 수식은 전단 저항(Shear Resistance)의 발달을 토양 강도(Soil Strength), 수직 하중, 누적 상대 변위(Accumulated Relative Displacement)와 연결한다.

전단 변형 매개변수(Shear Deformation Parameter) K는 발현된 전단응력이 한계값에 얼마나 빠르게 접근하는지를 결정한다. K가 작으면 주어진 변위에서 전단응력이 더 빠르게 발현되고, K가 크면 비슷한 저항을 형성하기 위해 더 많은 변형이 필요하다. K는 흔히 전단 변형 계수(Shear Deformation Modulus)라고 불리지만, 일반적인 탄성 강성(Elastic Stiffness)과 달리 길이(Length)의 차원을 가진다. 그 값은 토양 구조(Soil Structure), 밀도(Density), 함수량(Moisture Content), 실험 조건(Experimental Conditions)에 따라 달라진다.

전단 변위(Shear Displacement) j는 접촉하는 바퀴 표면(Wheel Surface)과 토양 사이에서 누적된 상대 운동(Accumulated Relative Movement)을 의미한다. 이는 로봇이 이동한 전체 거리(Total Travel Distance)나 순간 미끄러짐 속도(Instantaneous Slip Velocity)와 반드시 같지는 않다. 구름 바퀴(Rolling Wheel)에 적용할 때 국부 전단 변위(Local Shear Displacement)는 바퀴 회전(Wheel Rotation), 전진 속도(Forward Velocity), 접촉 형상(Contact Geometry), 토양 요소(Soil Element)가 접촉 영역에 머무르는 시간에 따라 달라진다. 정확한 j 계산은 의미 있는 견인력 예측에 필수적이다.

종방향 미끄러짐(Longitudinal Slip)은 바퀴 운동학(Wheel Kinematics)과 전단 변형(Shear Deformation)을 연결하는 중요한 요소이다. 구동 바퀴(Driven Wheel)에서는 일반적으로 바퀴 원주 속도(Wheel Circumferential Speed)가 실제 전진 속도보다 클 때 미끄러짐이 증가한다. 이러한 차이는 접촉 영역(Contact Region) 내부에서 상대 운동을 발생시키고 토양 전단 저항을 점진적으로 발현시킨다. 그러나 미끄러짐률(Slip Ratio)과 전단 변위 사이의 관계는 선택한 바퀴 모델(Wheel Model)에 따라 달라지므로 하나의 비례상수(Proportionality Constant)로 보편적으로 표현할 수 없다.

단순화된 강체 바퀴 모델(Simplified Rigid-Wheel Model)에서는 접촉 호(Contact Arc)를 따라 바퀴 표면과 토양 사이의 상대 속도(Relative Velocity)로부터 국부 전단 변위를 유도할 수 있다. 누적 변위는 각도 위치(Angular Position), 바퀴 반경(Wheel Radius), 미끄러짐률, 진입 조건(Entry Conditions)에 따라 변화한다. 따라서 전단응력은 일반적으로 접촉 영역 전체에 균일하게 분포하지 않는다. 이러한 분포를 적분(Integration)하면 바퀴 추진력(Wheel Propulsion)에 기여하는 접선 방향 힘을 구할 수 있으며, 미끄러짐이 견인력에 미치는 영향을 설명할 수 있다.

수직응력 분포(Normal Stress Distribution)는 모델이 예측하는 전단 저항에 큰 영향을 미친다. 다른 토양 특성이 일정할 때 유효수직응력이 높은 영역은 일반적으로 더 큰 마찰 전단 용량(Frictional Shear Capacity)을 가진다. 그러나 실제 응력 분포는 침하(Sinkage), 바퀴 형상(Wheel Geometry), 토양 변형, 접촉 이력(Contact History)에 따라 달라진다. 야노시-하나모토 전단 거동을 보정된 압력-침하 모델(Calibrated Pressure-Sinkage Model)과 결합하면 수직 및 접선 접촉력(Normal and Tangential Contact Forces)을 더욱 현실적으로 추정할 수 있다.

이 모델은 토양이 보유한 가용 전단강도(Available Soil Shear Strength)와 특정 변위에서 실제로 발현된 비율을 구분한다. 토양이 상당한 한계 강도(Limiting Strength)를 가지고 있더라도 상대 변위가 충분하지 않으면 바퀴가 해당 저항을 완전히 활용하지 못할 수 있다. 반대로 변위가 계속 증가하면 전단응력의 추가 증가량은 점차 감소한다. 이러한 포화 거동(Saturation Behavior)은 바퀴 미끄러짐이 증가하더라도 유효 견인력(Useful Traction)이 반드시 비례하여 증가하지 않는 이유를 설명한다.

견인력 생성(Traction Generation)을 계산하려면 유효 바퀴-토양 접촉 영역(Effective Wheel-Soil Contact Region)에 걸친 국부 전단응력을 적분해야 한다. 그 결과 발생하는 접선 방향 힘(Tangential Force)은 전진 추진력(Forward Propulsion)에 기여하지만, 경사진 접촉면(Inclined Contact Surface)에 작용하는 수직응력은 반대 방향의 종방향 힘(Longitudinal Force)을 발생시킬 수 있다. 따라서 순견인력(Net Drawbar Pull)은 전단에 의해 생성된 추진력(Shear-Generated Thrust)과 주행 저항(Motion Resistance)에 의해 결정된다. 야노시-하나모토 방정식은 전단 성분을 제공하지만 전체 바퀴 힘 평형(Wheel Force Balance)을 독립적으로 결정하지는 않는다.

토양 점착력(Soil Cohesion)과 내부마찰(Internal Friction)은 서로 다른 메커니즘(Mechanism)을 통해 한계 전단응력에 영향을 미친다. 채택한 강도 모델(Strength Model)에서 점착력은 수직응력과 독립적으로 저항을 제공하는 반면, 마찰 저항(Frictional Resistance)은 유효수직하중(Effective Normal Loading)이 증가함에 따라 커진다. 점착성 토양(Cohesive Soil)에서는 비교적 낮은 수직 압력에서도 상당한 전단 저항이 유지될 수 있다. 입상 토양(Granular Soil)에서는 바퀴 하중과 토양 구속 상태(Soil Confinement)의 변화가 가용 견인 능력(Available Traction Capacity)에 큰 영향을 미칠 수 있다.

이 모델은 일반적으로 직접 전단 시험(Direct Shear Test) 또는 특수 전단 변위 실험(Specialized Shear-Displacement Experiment)을 통해 보정한다. 토양 시료(Soil Sample)에 통제된 수직 하중을 가하면서 상대 변위와 저항 전단력(Resisting Shear Force)을 측정한다. 그 결과 얻은 전단응력-변위 곡선(Shear Stress-Displacement Curve)은 한계 강도와 특성 변형 매개변수(Characteristic Deformation Parameter)에 관한 정보를 제공한다. 여러 수직응력 수준에서 시험하면 강도 관련 영향과 변형 거동을 구분하고 매개변수 식별(Parameter Identification)의 정확도를 높일 수 있다.

신뢰성 있는 매개변수 추정(Parameter Estimation)을 위해서는 일관된 토양 준비(Soil Preparation)와 대표적인 하중 조건(Representative Loading Conditions)이 필요하다. 밀도, 함수량, 입도 분포(Particle Size Distribution), 다짐 이력(Compaction History), 전단 속도(Shear Rate)는 측정된 거동을 변화시킬 수 있다. 실험 곡선(Experimental Curve)은 응력 발현(Stress Mobilization)을 충분히 특성화할 수 있는 변위 범위에서 평가해야 한다. 측정된 토양이 뚜렷한 최대 강도(Peak Strength)에 도달한 후 상당한 연화(Softening)를 나타내면 고전적인 지수 관계(Classical Exponential Relationship)는 전체 반응을 재현하지 못할 수 있다.

야노시-하나모토 모델은 한계 전단응력으로 단조롭게 접근하는 거동(Monotonic Approach)을 가정하므로 모든 형태의 토양 파괴(Soil Failure)를 명시적으로 표현하지는 않는다. 일부 조밀한 입상 토양(Dense Granular Soil)은 최대 강도에 도달한 후 변형 연화(Strain Softening)를 나타내며, 교란된 토양(Disturbed Soil)은 반복 전단(Repeated Shearing) 중 구조적 열화(Structural Degradation)를 경험할 수 있다. 이러한 거동을 표현하려면 수정된 구성 관계(Modified Constitutive Relationship)나 추가 상태 변수(State Variable)가 필요하다. 따라서 고전 모델은 보편적인 토양 법칙(Universal Soil Law)이 아니라 경험적 근사(Empirical Approximation)로 취급해야 한다.

바퀴 트레드 형상(Wheel Tread Geometry)은 바퀴와 지형 사이의 전단 상호작용(Shear Interaction)을 크게 변화시킬 수 있다. 매끄러운 타이어(Smooth Tire)는 주로 표면 접촉과 토양 변형을 통해 전단력을 전달하지만, 돌출된 러그(Lug)가 있는 타이어는 더 깊은 토양 영역과 맞물려 추가적인 기계적 저항(Mechanical Resistance)을 형성할 수 있다. 따라서 유효 전단 변위 반응(Effective Shear-Displacement Response)은 단순한 평판 전단 시험(Flat Shear Plate Test)에서 측정한 결과와 다를 수 있다. 정확한 견인력 예측이 필요하다면 보정 과정에서 트레드 형상을 고려해야 한다.

소형 로봇 바퀴(Small Robotic Wheel)는 접촉 길이(Contact Length)와 가용 전단 변위(Available Shear Displacement)가 제한될 수 있어 추가적인 어려움을 가진다. 특히 K가 접촉 길이에 비해 큰 경우 짧은 접촉 영역은 전단응력이 발달할 수 있는 거리를 제한한다. 토양 입자(Soil Particle)와 표면 불규칙성(Surface Irregularity)도 바퀴 치수에 비해 상대적으로 중요해질 수 있다. 이러한 영향은 대형 지반역학 실험(Larger-Scale Terramechanics Experiment)에서 얻은 매개변수의 전이 가능성(Transferability)을 감소시킬 수 있다.

다륜 로봇(Multiwheel Robot)은 앞선 바퀴와 이미 교란된 토양 사이의 상호작용을 경험한다. 선행 바퀴(Leading Wheel)는 후속 바퀴(Following Wheel)가 동일한 주행 흔적(Track)에 진입하기 전에 지반을 다지거나 느슨하게 만들고 전단 변형을 발생시킬 수 있다. 따라서 후속 바퀴가 경험하는 유효 점착력(Effective Cohesion), 마찰 거동(Frictional Behavior), 전단 변형 매개변수는 초기값과 달라질 수 있다. 모든 바퀴에 동일한 비교란 토양 조건(Undisturbed Soil Conditions)을 가정하는 모델은 중요한 견인력 차이를 간과할 수 있다.

스키드 조향(Skid Steering) 중에는 바퀴에서 종방향 전단 변형(Longitudinal Shear Deformation)과 횡방향 전단 변형(Lateral Shear Deformation)이 동시에 발생한다. 고전적인 1차원 야노시-하나모토 관계(One-Dimensional Janosi-Hanamoto Relationship)는 이러한 복합 하중 조건(Combined Loading Condition)을 직접 해석하지 않는다. 확장된 모델(Extended Formulation)은 전단 변위를 벡터(Vector)로 표현하고 상대 운동 방향에 따라 발현된 저항을 분배할 수 있다. 이러한 접근법은 특히 선회 저항(Turning Resistance)과 지형 교란(Terrain Disturbance)을 예측할 때 추가적인 가정과 검증이 필요하다.

동적 바퀴 운행(Dynamic Wheel Operation)은 변위 의존적 전단 모델(Displacement-Dependent Shear Model)만으로 설명하기 어려운 영향을 발생시킨다. 급가속(Rapid Acceleration), 수직 하중 변화(Changing Normal Load), 충격 현상(Impact Event), 토양의 속도 민감성(Rate Sensitivity)은 응력 반응(Stress Response)을 변화시킬 수 있다. 포화 지형(Saturated Terrain)에서는 간극수압 변화(Pore-Pressure Change)가 유효 강도(Effective Strength)를 추가로 변화시킬 수 있다. 이러한 조건에서는 고전적인 야노시-하나모토 관계 외에 속도 의존적 모델(Rate-Dependent Model)이나 과도 토양 모델(Transient Soil Model)이 필요할 수 있다.

수치 구현(Numerical Implementation)에서는 일반적으로 바퀴-토양 접촉 영역을 이산 요소(Discrete Element)로 분할한다. 각 요소에 국부 수직응력(Local Normal Stress)과 누적 전단 변위(Accumulated Shear Displacement)를 할당하고, 이를 이용하여 발현된 전단응력을 계산한다. 이후 응력 분포를 적분하여 구동 추진력(Driving Thrust)과 토크(Torque)를 추정한다. 수치 정확도(Numerical Accuracy)는 접촉 이산화(Contact Discretization), 경계 가정(Boundary Assumption), 미끄러짐 계산(Slip Calculation), 시뮬레이션 전체에 사용되는 토양 매개변수의 일관성에 따라 달라진다.

실험적 검증(Experimental Validation)은 서로 다른 바퀴 하중(Wheel Load), 미끄러짐률(Slip Ratio), 지형 조건(Terrain Condition)에서 예측된 견인 거동(Predicted Traction Behavior)과 측정값을 비교해야 한다. 유용한 측정 항목에는 순견인력(Drawbar Pull), 바퀴 토크(Wheel Torque), 침하(Sinkage), 견인 효율(Traction Efficiency)이 포함된다. 여러 운전점(Operating Point)을 시험하면 하나의 매개변수 집합(Parameter Set)이 토양 반응을 적절하게 표현하는지 판단할 수 있다. 예측과 측정 사이의 차이는 부정확한 전단 변위 계산, 변화하는 토양 조건, 가정한 응력 분포의 한계를 나타낼 수 있다.

전단 변형 매개변수 K, 점착력(Cohesion), 마찰각(Friction Angle), 수직응력(Normal Stress)의 불확실성(Uncertainty)은 예측 전단력(Predicted Shear Force)으로 전파된다. 토양 조건은 공간적으로 변화하고 운행 중에도 달라지므로 하나의 보정된 매개변수 집합(Calibrated Parameter Set)이 전체 경로를 설명하지 못할 수 있다. 민감도 분석(Sensitivity Analysis)은 견인력 예측을 지배하는 매개변수를 식별하고 보수적인 운용 한계(Conservative Operating Limit)를 설정하는 데 활용된다. 이러한 평가는 불확실한 실외 조건에서 로봇이 이동성을 유지해야 할 때 특히 중요하다.

이동 로봇 공학(Mobile Robot Engineering)에서 야노시-하나모토 모델은 토양 전단강도(Soil Shear Strength), 바퀴 미끄러짐(Wheel Slip), 생성된 견인력(Generated Traction)을 연결하는 실용적인 관계를 제공한다. 이 모델은 압력-침하 관계(Pressure-Sinkage Relationship), 현실적인 바퀴 형상(Realistic Wheel Geometry), 실험적으로 검증된 접촉역학(Experimentally Validated Contact Mechanics)과 결합할 때 가장 큰 가치를 가진다. 이러한 요소들은 변형 가능한 지반에서 운행하는 자율 로봇(Autonomous Robot)의 견인력 추정(Traction Estimation), 바퀴 및 구동계 설계(Wheel and Drivetrain Design), 미끄러짐 제어(Slip Control), 이동 성능 평가(Mobility Assessment)를 지원한다.

## 04.04 Wong Wheel Soil Interaction Theory

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

웡 바퀴-토양 상호작용 이론(Wong Wheel-Soil Interaction Theory)은 변형 가능한 지반(Deformable Ground)에서 주행하는 바퀴의 역학적 거동(Mechanical Behavior)을 예측하기 위한 포괄적인 지반역학 체계(Terramechanics Framework)를 제공한다. 이 이론은 토양 압력(Soil Pressure), 전단 변형(Shear Deformation), 바퀴 형상(Wheel Geometry), 차량 하중(Vehicle Loading)을 통합하여 이동성(Mobility)을 설명한다. 자율이동로봇(Autonomous Mobile Robot)에서는 다양한 지형 조건(Terrain Conditions)에 따른 바퀴 침하(Wheel Sinkage), 구동 추진력(Driving Thrust), 주행 저항(Motion Resistance), 요구 토크(Torque Demand), 견인 성능(Traction Performance)을 추정하는 데 활용된다.

이 이론적 체계(Theoretical Framework)는 바퀴와 변형 가능한 지형 사이의 곡면 접촉 영역(Curved Contact Region)에서 응력(Stress)이 어떻게 형성되는지를 분석함으로써 기본적인 토양역학(Soil Mechanics)을 확장한다. 단순화된 강체 표면 마찰 모델(Rigid-Surface Friction Model)과 달리 바퀴-토양 상호작용(Wheel-Soil Interaction)은 토양 관입(Soil Penetration), 접촉 형상(Contact Geometry), 분포 응력(Distributed Stress)을 고려해야 한다. 바퀴 하중이나 미끄러짐(Slip)이 변하면 접촉 조건과 기계적 힘(Mechanical Force)도 달라지므로 이러한 과정은 서로 강하게 결합되어 있다.

웡 이론(Wong\'s Theory)의 핵심 특징은 바퀴-토양 접촉 호(Wheel-Soil Contact Arc)를 따라 수직응력(Normal Stress)과 전단응력(Shear Stress)을 표현하는 것이다. 수직응력은 바퀴의 수직 하중(Vertical Wheel Load)을 지지하며, 전단응력은 종방향 추진력(Longitudinal Propulsion)과 저항에 기여한다. 두 응력은 접촉 영역 전체에 균일하게 분포하지 않고 각도 위치(Angular Position)에 따라 변화한다. 이러한 응력 분포(Stress Distribution)는 토양 특성(Soil Properties), 바퀴 반경(Wheel Radius), 바퀴 폭(Wheel Width), 침하량(Sinkage), 운행 조건(Operating Conditions)에 따라 결정된다.

바퀴 접촉 형상(Wheel Contact Geometry)은 일반적으로 바퀴 중심(Wheel Center)을 기준으로 측정한 각도 좌표(Angular Coordinates)를 이용하여 설명한다. 진입각(Entry Angle)은 바퀴가 변형되지 않은 지형과 처음 접촉하는 위치를 나타내며, 이탈각(Exit Angle)은 접촉이 종료되는 위치를 의미한다. 이러한 경계는 바퀴 침하량과 가정한 토양 변형 형상(Soil Deformation Geometry)에 따라 달라진다. 접촉 영역을 정확하게 결정하는 것은 응력을 적분(Integration)할 범위를 설정하기 때문에 필수적이다.

압력-침하 관계(Pressure-Sinkage Relationship)는 수직응력을 계산하는 기초를 제공한다. 베커 유형 경험식(Bekker-Type Empirical Formulation)은 실험적으로 식별된 토양 매개변수(Soil Parameters)를 이용하여 국부 토양 관입(Local Soil Penetration)과 접촉 압력(Contact Pressure)을 연결한다. 바퀴 모델(Wheel Model)에서는 국부 관입 깊이가 각도 위치에 따라 달라지므로 불균일한 응력 분포(Nonuniform Stress Distribution)가 형성된다. 그러나 압력판 시험(Plate Test)에서 유도한 압력-침하 방정식을 직접 적용하려면 바퀴 형상과 토양 변형에 관한 추가적인 가정이 필요하다.

웡 유형 모델(Wong-Type Model)은 접촉 영역 내부에 최대 수직응력 위치(Maximum Normal Stress Location)를 도입하는 경우가 많다. 최대 응력의 위치는 미끄러짐, 토양 상태(Soil Condition), 하중 거동(Loading Behavior)에 따라 이동할 수 있다. 구간별 응력 분포(Piecewise Stress Distribution)는 최대 응력각(Maximum Stress Angle)의 전후에서 서로 다른 반응을 표현할 수 있다. 이러한 수식은 순수한 기하학적 압력 분포(Geometric Pressure Distribution)보다 높은 유연성을 제공하지만, 추가 매개변수에 대한 실험적 보정(Experimental Calibration)이 필요하다.

바퀴에 작용하는 수직력(Normal Force)은 분포된 접촉 응력(Distributed Contact Stress)의 수직 성분을 적분하여 구한다. 강체 바퀴(Rigid Wheel)의 경우 적분 과정에서 바퀴 반경, 폭, 접촉각(Contact Angle), 국부 응력 방향(Local Stress Orientation)을 고려한다. 채택한 부호 규약(Sign Convention)에 따라 수직응력과 전단응력 모두 수직 방향 힘 평형(Vertical Force Balance)에 기여할 수 있다. 준정적 조건(Quasi-Static Conditions)에서는 계산된 지지력(Support Force)이 바퀴에 가해진 하중과 평형(Equilibrium)을 이루어야 한다.

전단응력 생성(Shear Stress Generation)은 일반적으로 야노시-하나모토 관계(Janosi-Hanamoto Relationship)를 이용하여 설명한다. 이 관계는 발현된 전단 저항(Mobilized Shear Resistance)을 누적 전단 변위(Accumulated Shear Displacement)와 연결한다. 한계 전단강도(Limiting Shear Strength)는 토양 점착력(Soil Cohesion), 유효수직응력(Effective Normal Stress), 내부마찰각(Internal Friction Angle)에 따라 결정된다. 이러한 결합은 바퀴 표면과 지지 토양 사이에서 상대 운동(Relative Motion)이 발생할 때 견인력(Traction)이 점진적으로 발달하는 과정을 모델에 반영한다.

바퀴 미끄러짐(Wheel Slip)은 접촉 영역 전체의 전단 변위 분포(Shear Displacement Distribution)에 영향을 미친다. 구동 바퀴(Driven Wheel)가 전진 속도에 대응하는 순수 구름 속도보다 빠르게 회전하면 바퀴와 토양 사이에 상대 변위가 누적된다. 그 결과 전단응력은 일반적으로 변위가 증가함에 따라 커지다가 한계값에 접근한다. 정확한 관계는 바퀴 운동학(Wheel Kinematics), 접촉 형상, 토양 이동(Soil Movement)을 설명하기 위해 사용한 가정에 따라 달라진다.

구동 추진력(Driving Thrust)은 접촉 영역에서 전단응력의 종방향 성분(Longitudinal Component)을 적분하여 계산한다. 곡면 바퀴 표면(Curved Wheel Surface)에 작용하는 수직응력은 토양 변형과 관련된 반대 방향의 종방향 힘을 발생시킬 수 있다. 전진 추진력(Forward Thrust)과 주행 저항(Motion Resistance)의 차이가 차량 추진에 사용할 수 있는 순견인력(Net Drawbar Pull)을 결정한다. 이러한 구분은 큰 바퀴 토크(Wheel Torque)가 반드시 그에 상응하는 유효 견인력(Useful Traction)을 발생시키지는 않기 때문에 중요하다.

바퀴 요구 토크(Wheel Torque Requirement)는 바퀴 중심에 대한 분포 접선 접촉력(Distributed Tangential Contact Force)의 모멘트(Moment)로 결정된다. 단순화된 강체 바퀴 가정(Simplified Rigid-Wheel Assumption)에서는 전단응력이 구동 토크(Driving Torque)의 주요 성분을 제공한다. 타이어 변형(Tire Deformation), 베어링 마찰(Bearing Friction), 구동계 비효율(Drivetrain Inefficiency), 토양 교란(Soil Disturbance)으로 인해 추가 손실이 발생할 수 있다. 이러한 성분을 구분하면 추진 시스템(Propulsion System)의 다른 기계적 손실과 지형에 따른 토크 요구량을 분리하여 분석할 수 있다.

침하(Sinkage)는 여러 상호 연관된 메커니즘을 통해 이동성(Mobility)에 영향을 미친다. 관입 깊이가 증가하면 접촉 길이(Contact Length), 수직응력 분포(Normal Stress Distribution), 토양 다짐(Soil Compaction), 저항력의 기하학적 방향(Geometry of Resisting Forces)이 변화한다. 침하량 증가는 접촉 면적(Contact Area)을 확대하는 동시에 주행 저항을 증가시킬 수 있다. 따라서 침하와 이동성 사이의 관계는 항상 유리하거나 불리한 것이 아니며, 견인력 생성(Traction Generation) 및 토양 강도(Soil Strength)와 함께 평가해야 한다.

주행 저항(Motion Resistance)에는 바퀴가 전진하면서 토양을 다지고 이동시키는 데 필요한 기계적 노력(Mechanical Effort)이 포함된다. 연약 지형(Soft Terrain)에서는 낮은 주행 속도(Travel Speed)에서도 이러한 저항이 상당히 커질 수 있다. 웡 이론은 응력 분포와 토양 변형을 저항력(Resistance Force)에 연결하는 방법을 제공한다. 그러나 불도징 효과(Bulldozing Effect), 횡방향 토양 변위(Lateral Soil Displacement), 복잡한 지반 파괴(Terrain Failure)를 설명하려면 기본적인 강체 바퀴 접촉 모델을 넘어서는 보완적인 수식이 필요할 수 있다.

바퀴 치수(Wheel Dimensions)는 예측되는 상호작용 힘(Interaction Forces)에 큰 영향을 미친다. 반경을 증가시키면 접촉각과 기하학적 관입(Geometric Penetration)이 변화하며, 폭을 증가시키면 하중 작용 면적(Loaded Area)과 토양 압력 반응(Soil Pressure Response)이 달라진다. 이러한 효과는 바퀴 하중과 토양 매개변수와 상호작용한다. 따라서 모래(Sand), 토양(Soil), 기타 변형 가능한 표면을 주행하는 실외 이동 로봇(Outdoor Mobile Robot)의 바퀴를 선정할 때 직경(Diameter)과 폭(Width)을 독립적으로 평가하기보다 함께 고려해야 한다.

이 이론은 미끄러짐률(Slip Ratio), 순견인력(Drawbar Pull), 토크(Torque), 견인 효율(Traction Efficiency) 사이의 관계를 통해 다양한 운행 조건을 비교하는 기초를 제공한다. 미끄러짐이 작으면 전단 변위가 충분하지 않아 발현된 견인력(Mobilized Traction)이 제한될 수 있다. 미끄러짐이 증가하면 추진력 생성(Thrust Generation)이 향상될 수 있지만, 과도한 미끄러짐은 유효 추진력의 비례적인 증가 없이 토양 교란과 에너지 소비(Energy Consumption)를 증가시킬 수 있다. 최적 운행 영역(Optimum Operating Region)은 지형과 차량 특성에 따라 달라진다.

견인 효율(Traction Efficiency)은 구동 바퀴에 공급된 기계적 동력(Mechanical Power)이 유효한 순견인 작업(Useful Drawbar Work)으로 얼마나 효율적으로 변환되는지를 나타낸다. 이는 바퀴 각속도(Wheel Angular Velocity), 구동 토크(Driving Torque), 전진 속도(Forward Speed), 순견인력에 따라 달라진다. 웡 유형 계산(Wong-Type Calculation)은 접촉역학(Contact Mechanics)을 이용하여 이러한 값을 추정하고 바퀴 구성(Wheel Configuration)을 비교할 수 있게 한다. 정확한 효율 예측을 위해서는 외부 저항(External Resistance)과 구동계 손실(Drivetrain Losses)을 일관되게 처리해야 한다.

여러 바퀴 사이의 상호작용(Multiwheel Interaction)은 선행 바퀴에 의해 변화된 토양을 후속 바퀴가 통과할 수 있기 때문에 추가적인 복잡성을 발생시킨다. 앞바퀴(Front Wheel)는 지형을 다지거나 교란하여 뒤따르는 바퀴의 침하와 전단 저항(Shear Resistance)을 변화시킬 수 있다. 따라서 4륜 및 6륜 로봇 차량(Four-Wheel and Six-Wheel Robotic Vehicle)은 개별 바퀴의 치수가 동일하더라도 서로 다른 견인력 분포(Traction Distribution)를 나타낼 수 있다. 차량 수준 모델(Vehicle-Level Model)은 하중 분담(Load Sharing)과 변화된 토양 조건을 고려해야 한다.

변형 가능한 지반에서의 조향(Steering)은 추가적인 횡방향 전단력(Lateral Shear Force)과 토양 변위(Soil Displacement)를 수반한다. 스키드 조향(Skid Steering) 중에는 바퀴에서 종방향 및 횡방향 운동(Longitudinal and Lateral Motion)이 결합되어 발생하며, 이로 인한 저항은 1차원 종방향 모델(One-Dimensional Longitudinal Model)만으로 완전히 설명할 수 없다. 횡방향 응력(Lateral Stress), 선회 모멘트(Turning Moment), 지형 교란을 표현하려면 확장된 지반역학 모델(Extended Terramechanics Formulation)이 필요하다. 이러한 효과는 독립 구동 바퀴(Independently Driven Wheel)를 여러 개 사용하는 소형 로봇에서 특히 중요하다.

소형 바퀴(Small Wheel)에 적용할 때는 모델의 가정(Model Assumptions)을 주의 깊게 검토해야 한다. 바퀴 치수가 토양 덩어리(Soil Aggregate), 돌(Stone), 표면 불규칙성(Surface Irregularity)의 크기에 가까워지면 기존의 연속체 기반 토양 모델(Continuum-Based Soil Model)이 실제 거동을 충분히 대표하지 못할 수 있다. 짧은 접촉 영역(Short Contact Region)은 전단응력 발달도 제한할 수 있다. 따라서 대형 차량 바퀴(Large Vehicle Wheel)에 대해 보정된 매개변수를 경량 이동 로봇(Lightweight Mobile Robot)이나 초소형 실외 플랫폼(Miniature Outdoor Platform)에 적용하기 전에 검증해야 한다.

동적 운행(Dynamic Operation)은 준정적 바퀴-토양 평형(Quasi-Static Wheel-Soil Equilibrium)을 넘어서는 영향을 발생시킨다. 급가속(Rapid Acceleration), 충격(Impact), 현가장치 운동(Suspension Movement), 바퀴 하중 변화(Changing Wheel Load)는 응력 분포와 침하량을 변화시킬 수 있다. 토양 거동(Soil Behavior)은 변형 속도(Deformation Rate)와 수분 조건(Moisture Conditions)의 영향도 받을 수 있다. 웡 유형 모델은 유용한 역학적 기초를 제공하지만, 동적 이동성 예측(Dynamic Mobility Prediction)에는 추가적인 과도 토양 모델(Transient Soil Model)과 다물체 차량 동역학(Multibody Vehicle Dynamics)이 필요할 수 있다.

수치 구현(Numerical Implementation)에서는 일반적으로 바퀴 접촉 호(Wheel Contact Arc)를 각도 요소(Angular Element)로 이산화(Discretization)한다. 각 요소에서 선택한 토양 관계식(Soil Relationship)을 이용하여 국부 관입(Local Penetration), 수직응력, 전단 변위(Shear Displacement), 전단응력을 계산한다. 이후 수치 적분(Numerical Integration)을 통해 수직 지지력(Vertical Support Force), 종방향 힘(Longitudinal Force), 바퀴 토크를 구한다. 지정된 바퀴 하중과 운행 조건에 일치하는 침하량과 접촉 형상을 결정하기 위해 반복 계산(Iterative Calculation)이 필요할 수 있다.

모델 보정(Model Calibration)에는 대표적인 토양 측정(Representative Soil Measurement)과 바퀴 수준 실험(Wheel-Level Experiment)이 필요하다. 압력-침하 시험(Pressure-Sinkage Test)은 수직 변형 매개변수(Normal Deformation Parameter)를 식별하고, 전단 시험(Shear Test)은 토양 강도와 전단 변위 거동(Shear Displacement Behavior)을 특성화한다. 계측 바퀴 실험(Instrumented Wheel Experiment)은 침하량, 토크, 미끄러짐, 순견인력에 대한 측정값을 제공한다. 이러한 관측값을 예측값과 비교하면 적절한 매개변수를 식별하고 가정한 응력 분포의 타당성을 판단할 수 있다.

자연 지형(Natural Terrain)은 밀도(Density), 함수량(Moisture Content), 입자 구성(Particle Composition), 역학적 강도(Mechanical Strength)가 공간적으로 변화하기 때문에 상당한 불확실성(Uncertainty)이 존재한다. 반복 하중(Repeated Loading)이나 심한 토양 교란 이후에는 모델 매개변수도 달라질 수 있다. 민감도 분석(Sensitivity Analysis)은 예측 이동성(Predicted Mobility)에 가장 큰 영향을 미치는 매개변수를 식별하는 데 활용된다. 따라서 공학적 의사결정(Engineering Decision)은 공칭 예측값(Nominal Prediction)에만 의존하기보다 성능 범위(Performance Range)와 보수적인 운용 여유(Conservative Operating Margin)를 고려해야 한다.

웡 바퀴-토양 상호작용 이론은 토양역학과 실제 차량 이동성 공학(Vehicle Mobility Engineering)을 체계적으로 연결한다. 수직응력, 전단 변형, 바퀴 형상, 힘 평형(Force Equilibrium)을 통합함으로써 견인력, 침하량, 저항, 토크를 물리적 근거에 따라 추정할 수 있게 한다. 자율이동로봇에 이 이론을 적용할 때는 대표적인 보정(Representative Calibration), 현실적인 차량 모델(Realistic Vehicle Model), 목표 운행 지형(Intended Operating Terrain)에 걸친 실험적 검증(Experimental Validation)이 뒷받침되어야 가장 높은 신뢰성을 확보할 수 있다.

## 04.05 Soil Compaction and Bulldozing Resistance

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

토양 다짐(Soil Compaction)과 불도징 저항(Bulldozing Resistance)은 바퀴형 로봇(Wheeled Robot)이 변형 가능한 지형(Deformable Terrain)을 주행할 때 발생하는 주행 저항(Motion Resistance)의 주요 구성 요소이다. 다짐 저항(Compaction Resistance)은 바퀴 아래의 토양을 압축하는 데 필요한 기계적 일(Mechanical Work)에서 발생하며, 불도징 저항은 토양이 전방이나 측면으로 밀려나면서 형성된다. 이러한 메커니즘(Mechanism)은 추진 에너지(Propulsion Energy)를 소비하고 가용 순견인력(Available Drawbar Pull)을 감소시키므로 실외 이동 로봇(Outdoor Mobile Robot) 설계에서 반드시 고려해야 한다.

토양 다짐은 바퀴가 가하는 압력에 의해 토양 입자(Soil Particle)가 재배열되고 지반 내부의 공극 체적(Void Volume)이 감소할 때 발생한다. 그 결과 나타나는 변형(Deformation)에는 회복 가능한 탄성 변위(Elastic Displacement)와 영구적인 소성 침하(Plastic Settlement)가 포함될 수 있다. 느슨한 토양(Loose Soil)에서는 첫 번째 바퀴 통과(First Wheel Passage) 중 상당한 비가역 변형(Irreversible Deformation)이 발생할 수 있다. 다짐의 크기는 수직 하중(Normal Load), 토양 밀도(Soil Density), 함수량(Moisture Content), 접촉 형상(Contact Geometry), 하중 이력(Loading History)에 따라 달라진다.

압력-침하 관계(Pressure-Sinkage Relationship)는 토양을 변형시키는 데 필요한 에너지를 추정하기 위한 실용적인 기초를 제공한다. 베커 유형 모델(Bekker-Type Formulation)은 경험적 토양 매개변수(Empirical Soil Parameter)를 이용하여 관입 깊이(Penetration Depth)에 따른 수직 압력(Normal Pressure)의 증가를 설명한다. 압력을 침하량에 대해 적분(Integration)하면 하중 작용 중 단위 면적당 수행된 일(Work per Unit Area)을 구할 수 있다. 단순화된 가정(Simplified Assumption)에서는 이러한 변형 일(Deformation Work)을 구름 바퀴(Rolling Wheel)가 경험하는 저항과 연결할 수 있다.

압력-침하 관계가 p = Cz\^n으로 표현될 때 C는 결합된 토양 변형 계수(Combined Soil Deformation Coefficient)를 의미하며, 침하 깊이 z에 도달하는 데 필요한 단위 면적당 일은 W = Cz\^(n+1)/(n+1)로 계산된다. 이 식은 압력을 관입 깊이에 대해 적분하여 유도된다. 해당 식은 가정한 토양 반응(Soil Response)에 따른 하중 작용 일(Loading Work)을 설명하며, 탄성 회복(Elastic Recovery)이 발생하는 경우 전체 비가역 에너지 손실(Irreversible Energy Loss)을 자동으로 나타내지는 않는다.

단순화된 다짐 저항 추정(Simplified Compaction Resistance Estimate)은 토양 변형 일을 단위 이동 거리당 통과하는 지반 면적(Ground Area Traversed per Unit Distance)과 연결하여 얻을 수 있다. 폭 b의 강체 바퀴(Rigid Wheel)가 대표적인 바퀴 자국 깊이(Representative Rut Depth) z를 형성할 때, 가정한 압력-침하 법칙과 변형 형상(Deformation Geometry)이 적용 가능하다면 저항은 대략 Rc = bCz\^(n+1)/(n+1)로 표현된다. 보다 상세한 모델은 불균일 응력(Nonuniform Stress)과 하중 제거 거동(Unloading Behavior)을 고려한다.

바퀴 침하(Wheel Sinkage)는 관입 깊이가 증가할수록 더 많은 토양 체적(Soil Volume)을 변형시켜야 하므로 다짐 저항에 큰 영향을 미친다. 비선형 압력-침하 관계(Nonlinear Pressure-Sinkage Relationship)에 따라 침하량이 증가하면 저항도 급격히 증가할 수 있다. 따라서 적재 하중(Payload)이 조금만 증가하더라도 약한 지형(Weak Terrain)에서는 에너지 요구량(Energy Demand)이 불균형적으로 크게 증가할 수 있다. 이러한 효과는 연약 토양(Soft Soil)의 지반 지지력(Ground-Bearing Capacity) 한계에 가까운 조건에서 운행하는 로봇에 특히 중요하다.

바퀴 직경(Wheel Diameter)은 접촉 영역(Contact Region)의 형상과 바퀴 아래 압력 분포(Pressure Distribution)를 통해 다짐에 영향을 미친다. 큰 바퀴(Larger Wheel)는 동일한 침하량에서 일반적으로 더 긴 접촉 영역을 형성하므로 국부 토양 변형(Localized Soil Deformation)을 줄일 가능성이 있다. 그러나 실제 저항은 바퀴 하중(Wheel Load), 토양 특성(Soil Properties), 접촉 응력 분포(Contact Stress Distribution)에 따라 달라진다. 전체 바퀴-토양 상호작용(Wheel-Soil Interaction)을 고려하지 않고 직경만으로 다짐 손실(Compaction Loss)을 결정할 수는 없다.

바퀴 폭(Wheel Width)은 수직 하중(Vertical Load)이 지반으로 전달되는 면적에 영향을 미친다. 넓은 바퀴(Wider Wheel)는 특히 약한 토양에서 평균 접촉 압력(Average Contact Pressure)을 낮추고 관입(Penetration)을 제한할 수 있다. 그러나 폭을 증가시키면 바퀴가 관여하는 토양 체적이 달라지고 조향 저항(Steering Resistance)이 증가할 수도 있다. 따라서 효과적인 바퀴 크기 선정(Wheel Sizing)을 위해서는 침하 감소 효과와 질량(Mass), 공간 배치 제약(Packaging Constraints), 지형 의존적 저항 메커니즘(Terrain-Dependent Resistance Mechanism) 사이의 균형을 고려해야 한다.

불도징 저항(Bulldozing Resistance)은 바퀴가 단순히 접촉면 아래의 토양을 압축하는 대신 토양을 밀어내야 하는 상황에서 발생한다. 토양은 바퀴 전방에 축적되어 전진 운동(Forward Movement)에 저항하는 쐐기 형태(Wedge)를 형성할 수 있다. 이러한 저항의 크기는 관입 깊이, 토양 강도(Soil Strength), 바퀴 형상(Wheel Geometry), 밀려난 토양의 형상(Displaced Material Geometry)에 따라 달라진다. 깊은 바퀴 자국(Deep Rut)과 느슨한 입상 지형(Loose Granular Terrain)에서는 불도징 저항이 주행 저항의 중요한 구성 요소가 될 수 있다.

불도징 역학(Bulldozing Mechanics)은 토양 파괴(Soil Failure)와 잠재적인 전단면(Potential Shear Surface)을 따라 이동하는 토양 물질의 거동을 포함한다. 토양 점착력(Soil Cohesion), 내부마찰(Internal Friction), 단위중량(Unit Weight), 상재 압력(Surcharge Pressure)은 토양 덩어리(Soil Mass)를 이동시키는 데 필요한 힘에 영향을 미친다. 고전적인 토압 이론(Earth-Pressure Theory)과 수동 파괴 개념(Passive Failure Concept)은 유용한 근사치를 제공하지만, 바퀴에 의한 토양 변위는 3차원적(Three-Dimensional)이며 일반적인 옹벽 문제(Retaining-Wall Problem)에서 가정하는 조건과 다른 경우가 많다.

단순화된 불도징 모델(Simplified Bulldozing Model)은 밀려나는 토양을 바퀴 전방에 위치한 저항 쐐기(Resisting Wedge)로 취급한다. 필요한 힘은 쐐기의 형상과 중량(Weight), 토양 전단강도(Soil Shear Strength)를 이용하여 추정할 수 있다. 보다 발전된 모델은 곡선형 파괴면(Curved Failure Surface), 측면 토양 유출(Lateral Material Escape), 변화하는 바퀴 자국 형상(Changing Rut Geometry)을 고려한다. 이러한 모델은 토양 유동(Soil Flow)에 관한 가정이 필요하며, 대표적인 바퀴 실험(Wheel Experiment)을 통해 보정해야 한다.

다짐 저항(Compaction Resistance)과 불도징 저항은 물리적으로 관련되어 있지만 동일한 메커니즘으로 취급해서는 안 된다. 다짐은 주로 하중이 작용하는 접촉 영역(Loaded Contact Region) 아래의 변형을 포함하는 반면, 불도징은 바퀴 전방이나 측면으로 토양이 이동하는 현상을 포함한다. 두 과정은 동시에 발생할 수 있으며 침하량과 토양 구조(Soil Structure)의 변화를 통해 상호작용한다. 각각의 기여도를 분리하면 어떤 설계 변경(Design Change)이 주행 저항을 가장 효과적으로 감소시킬 수 있는지 판단하는 데 도움이 된다.

느슨한 모래(Loose Sand)에서는 바퀴가 상당한 토양 축적 없이 얕은 바퀴 자국(Shallow Rut)을 형성할 경우 다짐 저항이 지배적일 수 있다. 침하량이 증가하면 바퀴가 더 많은 모래를 전방으로 밀어내면서 불도징 저항이 증가할 수 있다. 이러한 메커니즘의 상대적 중요성(Relative Importance)은 바퀴 치수(Wheel Dimensions), 토양 밀도, 미끄러짐률(Slip Ratio), 하중 조건(Loading Conditions)에 따라 변화한다. 따라서 저항 모델(Resistance Model)은 고정된 기여 비율(Fixed Contribution Ratio)에 의존하기보다 실제 지형 반응(Actual Terrain Response)을 반영해야 한다.

점착성 토양(Cohesive Soil)은 변형 과정에 부착(Adhesion), 소성 유동(Plastic Flow), 국부 파괴(Localized Failure)가 포함될 수 있어 추가적인 복잡성을 가진다. 젖은 점토(Wet Clay)는 바퀴 표면 주변에 축적되어 건조한 입상 토양 모델(Dry Granular Soil Model)에서 예측하는 수준을 넘어서는 저항을 발생시킬 수 있다. 타이어 트레드(Tire Tread)에 달라붙는 토양은 유효 바퀴 형상(Effective Wheel Geometry)과 접촉 조건(Contact Conditions)을 변화시킬 수도 있다. 이러한 효과는 실험적 특성화(Experimental Characterization)가 필요하며 기본적인 압력-침하 관계만으로는 충분히 설명되지 않을 수 있다.

바퀴 미끄러짐(Wheel Slip)은 토양 교란(Soil Disturbance)을 증가시키고 다짐 저항과 불도징 저항 사이의 균형을 변화시킬 수 있다. 과도한 미끄러짐(Excessive Slip)은 접촉 영역에서 반복적인 전단 변형(Repeated Shearing)을 발생시켜 토양을 느슨하게 만들고 바퀴 자국을 깊게 할 수 있다. 침하량이 증가하면 바퀴 전방으로 이동하는 토양 체적도 증가할 수 있다. 이러한 되먹임 현상(Feedback Effect)은 바퀴가 상당한 구동 토크(Driving Torque)를 계속 발생시키더라도 견인 효율(Traction Efficiency)을 악화시킬 수 있다.

반복적인 바퀴 통과(Repeated Wheel Passage)는 토양 반응에 따라 저항을 감소시키거나 증가시킬 수 있다. 초기 하중(Initial Loading)은 느슨한 지반을 다져 후속 바퀴(Following Wheel)에 더 단단한 주행 흔적(Firmer Track)을 제공할 수 있다. 반대로 반복 전단은 토양 구조를 파괴하고 바퀴 자국 깊이(Rut Depth)를 증가시키며 지지력(Bearing Capacity)을 감소시킬 수 있다. 따라서 다륜 로봇(Multiwheel Robot)은 특히 연약 지형에서 지속적으로 운행할 때 선행 바퀴(Leading Wheel)와 후속 바퀴가 경험하는 서로 다른 지반 조건(Ground Conditions)을 고려해야 한다.

스키드 조향(Skid Steering)은 바퀴가 선회 모멘트(Turning Moment)를 발생시키는 동안 횡방향 운동(Lateral Motion)을 경험하므로 추가적인 토양 변위(Soil Displacement)를 유발한다. 그 결과 발생하는 횡방향 불도징 저항(Lateral Bulldozing Resistance)과 전단 저항(Shear Resistance)은 에너지 소비(Energy Consumption)를 크게 증가시킬 수 있다. 특정 조건에서는 넓은 타이어(Wider Tire)와 깊은 침하(Deep Sinkage)가 이러한 효과를 더욱 강화할 수 있다. 선회 저항(Turning Resistance)을 예측하려면 직진 구름 저항(Straight-Line Rolling Resistance)뿐 아니라 종방향 및 횡방향 토양 변형(Longitudinal and Lateral Soil Deformation)을 함께 고려하는 모델이 필요하다.

차량 질량(Vehicle Mass)의 영향은 단순히 수직 바퀴 하중(Normal Wheel Load)이 증가하는 것에 그치지 않는다. 질량이 증가하면 침하량, 다짐 일(Compaction Work), 불도징 힘(Bulldozing Force)이 동시에 증가할 수 있다. 불균일한 하중 분포(Uneven Load Distribution)는 특히 경사면(Slope)이나 장애물(Obstacle)을 통과할 때 특정 바퀴에 이러한 영향을 집중시킬 수 있다. 따라서 현가장치 설계(Suspension Design)와 바퀴 하중 분담(Wheel Load Sharing)은 안정성(Stability)과 견인 성능(Traction Performance)뿐 아니라 지형 저항(Terrain Resistance)에도 영향을 미친다.

토양 저항의 수치 해석(Numerical Analysis)은 경험적 압력-침하 관계(Empirical Pressure-Sinkage Relationship)를 기하학적 바퀴 모델(Geometric Wheel Model) 및 전단 변형 방정식(Shear Deformation Equation)과 결합할 수 있다. 접촉 응력(Contact Stress)을 적분하여 수직 지지력(Normal Support), 구동 추진력(Driving Thrust), 저항력(Resisting Force)을 추정한다. 보다 발전된 시뮬레이션(Simulation)은 유한요소법(Finite Element Method)이나 이산요소법(Discrete Element Method)을 이용하여 토양 변위와 파괴를 해석할 수 있다. 이러한 방법은 더 상세한 결과를 제공하지만 추가적인 재료 매개변수(Material Parameters), 계산 자원(Computational Resources), 검증(Validation)이 필요하다.

다짐 효과와 불도징 효과를 구분하기 위해서는 실험적 측정(Experimental Measurement)이 필수적이다. 계측 바퀴 시험(Instrumented Wheel Test)은 수직 하중, 침하량, 구동 토크, 미끄러짐, 순견인력(Drawbar Pull)을 기록할 수 있다. 바퀴 자국 단면(Rut Profile)과 이동된 토양 체적(Displaced Soil Volume)은 변형 메커니즘(Deformation Mechanism)에 관한 추가적인 근거를 제공한다. 서로 다른 바퀴 치수와 토양 준비 조건(Soil Preparation Conditions)에서 측정값을 비교하면 대표적인 운행 조건에서 어떤 저항 과정이 지배적인지 식별할 수 있다.

에너지 분석(Energy Analysis)은 토양 저항을 로봇의 운용 지속시간(Endurance) 및 구동계 용량 선정(Drivetrain Sizing)과 직접 연결한다. 일정한 저항력이 작용할 때 주행 저항을 극복하는 데 필요한 기계적 동력(Mechanical Power)은 주행 속도(Travel Speed)에 따라 증가한다. 추가적인 토크 요구량(Torque Demand)은 모터 전류(Motor Current), 열부하(Thermal Loading), 배터리 소비(Battery Consumption)를 증가시킬 수 있다. 따라서 토양 저항을 감소시키면 가용 견인력(Available Traction Force)을 반드시 증가시키지 않더라도 주행 가능 거리(Operating Range)와 열적 신뢰성(Thermal Reliability)을 개선할 수 있다.

자연 지형(Natural Terrain)에서는 토양 밀도, 함수량, 층상 구조(Layering), 교란 상태(Disturbance)가 다양하게 변화하므로 모델 불확실성(Model Uncertainty)이 상당하다. 단순화된 다짐 방정식(Simplified Compaction Equation)은 불도징이 중요해지는 조건에서 저항을 과소평가할 수 있으며, 지나치게 보수적인 모델(Overly Conservative Model)은 에너지 소비를 과대예측할 수 있다. 따라서 민감도 분석(Sensitivity Analysis)과 현장 측정(Field Measurement)을 활용하여 신뢰할 수 있는 저항 범위(Credible Resistance Range)와 목표 환경(Intended Environment)에 적합한 운용 여유(Operating Margin)를 설정해야 한다.

토양 다짐과 불도징 저항은 지형 변형(Terrain Deformation)과 실제 이동 로봇 성능(Practical Mobile Robot Performance)을 연결하는 필수적인 요소이다. 두 저항의 결합된 영향은 유효 순견인력(Useful Drawbar Pull)을 확보하기 전에 얼마나 많은 추진 노력(Propulsion Effort)이 소비되는지를 결정한다. 압력-침하 거동(Pressure-Sinkage Behavior), 토양 파괴역학(Soil Failure Mechanics), 바퀴 형상, 실험적 검증(Experimental Validation)을 통합하면 변형 가능한 지반에서 바퀴 선정(Wheel Selection), 적재 하중 계획(Payload Planning), 견인력 제어(Traction Control), 에너지 효율(Energy Efficiency)을 개선할 수 있다.

## 04.06 Wheel Sinkage Traction and Soil Failure

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

바퀴 침하(Wheel Sinkage), 견인력(Traction), 토양 파괴(Soil Failure)는 변형 가능한 지형(Deformable Terrain)에서 이동 로봇(Mobile Robot)이 추진력(Propulsion)을 유지할 수 있는지를 결정하는 밀접하게 결합된 현상이다. 침하는 바퀴-지면 접촉 형상(Wheel-Ground Contact Geometry)을 변화시키고, 견인력은 토양 전단 저항(Soil Shear Resistance)의 발현에 따라 결정되며, 토양 파괴는 작용 응력(Applied Stress)이 지반의 지지 능력(Supporting Capacity)을 초과할 때 발생한다. 이러한 상호작용을 이해하는 것은 이동성 한계(Mobility Limit)를 예측하고 주행 불능(Immobilization)을 방지하는 데 필수적이다.

바퀴 침하는 바퀴를 통해 전달되는 수직 하중(Vertical Load)이 지지 토양(Supporting Soil)을 변형시킬 때 발생한다. 관입 깊이(Penetration Depth)는 바퀴 반경(Wheel Radius), 폭(Width), 수직 하중(Normal Load), 토양 강성(Soil Stiffness), 하중 이력(Loading History)에 따라 달라진다. 적절한 침하는 접촉 면적(Contact Area)을 증가시키고 압력(Pressure)을 재분배할 수 있지만, 과도한 관입(Excessive Penetration)은 상당한 주행 저항(Motion Resistance)을 발생시킬 수 있다. 지반 지지(Ground Support)와 저항 사이의 균형은 지속적인 전진 운동(Forward Movement)이 가능한지를 결정한다.

압력-침하 관계(Pressure-Sinkage Relationship)는 바퀴 아래에서 발생하는 토양의 수직 변형(Vertical Deformation)을 추정하기 위한 경험적 기초(Empirical Basis)를 제공한다. 베커 유형 모델(Bekker-Type Model)은 실험적으로 결정된 계수(Experimentally Determined Coefficient)를 이용하여 접촉 압력(Contact Pressure)과 관입 깊이를 연결한다. 이러한 관계를 바퀴 형상(Wheel Geometry)과 결합하면 수직응력 분포(Normal Stress Distribution)와 평형 침하량(Equilibrium Sinkage)을 계산할 수 있다. 모델의 신뢰성(Reliability)은 대표적인 보정(Representative Calibration)과 토양 접촉 영역(Soil Contact Region)에 관한 가정에 따라 달라진다.

견인력은 바퀴 회전(Wheel Rotation)이 타이어 표면(Tire Surface)과 지지 지반(Supporting Ground) 사이에 상대 변위(Relative Displacement)를 발생시킬 때 생성된다. 이러한 변위는 토양 내부의 전단응력(Shear Stress)을 발현시켜 바퀴가 전진 추진력(Forward Thrust)을 발생시킬 수 있게 한다. 야노시-하나모토 모델(Janosi-Hanamoto Model)은 누적 변위(Accumulated Displacement)에 따라 전단 저항(Shear Resistance)이 점진적으로 증가하는 현상을 설명한다. 그러나 가용 견인력(Available Traction)은 토양 전단강도(Soil Shear Strength)와 변화하는 수직응력 분포에 의해 제한된다.

토양의 최대 전단 저항(Maximum Shear Resistance)은 일반적으로 모어-쿨롱 강도 관계(Mohr-Coulomb Strength Relationship)를 이용하여 근사한다. 단순화된 모델에서 토양 점착력(Soil Cohesion)은 수직응력과 독립적으로 저항에 기여하며, 마찰 저항(Frictional Resistance)은 유효 수직 하중(Effective Normal Loading)이 증가함에 따라 커진다. 바퀴가 요구하는 전단력(Shear Force)이 토양이 견딜 수 있는 수준을 초과하면 국부 파괴(Localized Failure)가 발생할 수 있다. 이로 인한 변형은 유효 추진력(Useful Propulsion)을 감소시키고 바퀴 미끄러짐(Wheel Slip)을 증가시킬 수 있다.

바퀴 미끄러짐은 견인력 요구(Traction Demand)와 토양 변형(Soil Deformation) 사이의 상호작용을 나타내는 중요한 지표(Indicator)이다. 구동 바퀴(Driven Wheel)에서는 바퀴 원주 속도(Circumferential Wheel Speed)가 차량의 실제 전진 속도(Actual Forward Speed)를 초과할 때 미끄러짐이 증가한다. 견인력을 발현하기 위해 일정 수준의 미끄러짐이 필요할 수 있지만, 과도한 미끄러짐(Excessive Slip)은 반복적인 토양 전단(Repeated Soil Shearing)과 점진적인 바퀴 자국 형성(Progressive Rut Formation)을 유발할 수 있다. 따라서 약한 지형에서 바퀴 회전 속도(Wheel Rotational Speed)를 증가시킨다고 반드시 차량 이동성(Vehicle Mobility)이 향상되는 것은 아니다.

토양 파괴는 지지력 파괴(Bearing Failure), 전단 파괴(Shear Failure), 점진적인 구조 열화(Progressive Structural Degradation)의 형태로 발생할 수 있다. 지지력 파괴는 지반이 과도한 변형 없이 작용 수직 하중을 지지할 수 없을 때 발생한다. 전단 파괴는 접선응력(Tangential Stress)이 가용 토양 강도(Available Soil Strength)를 초과할 때 발생한다. 점진적인 열화는 반복 하중(Repeated Loading)과 교란(Disturbance)이 토양 구조(Soil Structure)를 변화시키면서 발생한다. 이러한 메커니즘은 중첩되어 이동성 조건(Mobility Conditions)을 급격히 악화시킬 수 있다.

지지력(Bearing Capacity)은 로봇이 무거운 적재 하중(Heavy Payload)을 운반하거나 포화 지반(Saturated Ground)에서 운행할 때 특히 중요하다. 접촉 압력이 토양의 지지 한계(Supporting Limit)에 접근하면 하중이 비교적 조금 증가하더라도 침하량이 급격히 증가할 수 있다. 이때 바퀴가 지반 깊숙이 묻히면서 저항이 증가하고 지상고(Ground Clearance)가 감소할 수 있다. 기존 지지력 방정식(Conventional Bearing-Capacity Equation)은 유용한 기초를 제공하지만, 곡면 바퀴 접촉(Curved Wheel Contact)에 적용하려면 추가적인 기하학적 해석(Geometric Interpretation)이 필요하다.

침하와 견인력 사이의 상호작용은 깊은 관입이 가용 접촉 면적과 주행 저항을 동시에 변화시키기 때문에 비선형적(Nonlinear)이다. 접촉 길이(Contact Length)가 증가하면 전단력(Shear Force)이 발생할 수 있는 표면이 확대될 수 있다. 동시에 더 많은 토양이 이동하면서 다짐 저항(Compaction Resistance)과 불도징 저항(Bulldozing Resistance)이 증가할 수 있다. 따라서 총 구동 추진력(Gross Driving Thrust)이 증가하더라도 침하량 증가가 반드시 순견인력(Net Drawbar Pull)을 향상시키는 것은 아니다.

순견인력은 바퀴-토양 접촉면(Wheel-Soil Interface)에서 발생한 추진력에서 지형 관련 저항(Terrain-Related Resistance)을 차감한 후 남는 유효 종방향 힘(Useful Longitudinal Force)을 의미한다. 바퀴는 상당한 전단력을 발생시키면서도 그 힘의 많은 부분을 토양 변형에 소비할 수 있다. 이는 높은 모터 토크(Motor Torque)와 낮은 차량 전진 성능(Vehicle Progress)이 동시에 나타날 수 있는 이유를 설명한다. 이동성 평가(Mobility Assessment)에서는 견인력 생성과 저항을 독립적으로 평가하기보다 두 요소를 함께 고려해야 한다.

바퀴 직경(Wheel Diameter)은 접촉 형상과 관입 거동(Penetration Behavior)을 통해 토양 파괴에 영향을 미친다. 큰 바퀴(Larger Wheel)는 유사한 하중 조건에서 작은 바퀴보다 다른 진입각(Entry Angle)과 접촉 길이를 형성한다. 이러한 기하학적 차이는 특정 조건에서 국부 관입(Localized Penetration)의 심각성을 감소시킬 수 있다. 그러나 개선 효과는 토양 강도, 바퀴 하중(Wheel Load), 타이어 구조(Tire Construction)에 따라 달라지므로 직경만으로 약한 지반의 성공적인 통과를 보장할 수는 없다.

바퀴 폭(Wheel Width)은 접촉 압력과 주행 중 관여하는 토양 체적(Soil Volume)에 영향을 미친다. 폭을 증가시키면 특히 지반 지지력이 낮을 때 평균 압력(Average Pressure)을 낮추고 침하를 제한할 수 있다. 그러나 넓은 바퀴는 추가적인 조향 저항(Steering Resistance)을 경험하거나 횡방향 운동(Lateral Motion) 중 더 많은 토양과 상호작용할 수 있다. 따라서 바퀴 치수(Wheel Dimensions)는 지지력, 견인력, 저항, 차량 공간 배치 요구사항(Vehicle Packaging Requirements)을 함께 고려하여 최적화해야 한다.

타이어 트레드 형상(Tire Tread Geometry)은 전단력이 지반으로 전달되는 메커니즘을 변화시킨다. 매끄러운 타이어(Smooth Tire)는 주로 표면 마찰(Surface Friction)과 분포된 토양 변형(Distributed Soil Deformation)에 의존하는 반면, 돌기형 타이어(Lugged Tire)는 더 깊은 토양과 맞물려 추가적인 기계적 저항(Mechanical Resistance)을 발생시킬 수 있다. 공격적인 트레드 패턴(Aggressive Tread Pattern)은 특정 조건에서 견인력을 개선할 수 있지만 토양 교란도 증가시킬 수 있다. 효과는 지형 유형(Terrain Type), 함수 상태(Moisture Condition), 운행 미끄러짐(Operating Slip)에 따라 달라진다.

느슨한 입상 토양(Loose Granular Soil)은 반복적인 바퀴 하중에 의해 점진적인 침하와 입자 재배열(Particle Rearrangement)을 나타내는 경우가 많다. 중간 수준의 미끄러짐(Moderate Slip)에서는 바퀴가 전진 추진에 충분한 전단 저항을 발생시킬 수 있다. 그러나 과도한 미끄러짐에서는 입자 변위(Particle Displacement)와 바퀴 자국 심화(Rut Deepening)로 인해 저항이 유효 추진력보다 빠르게 증가할 수 있다. 이러한 거동은 결국 바퀴 공회전(Wheel Spin)을 발생시켜 회전 운동(Rotational Motion)은 계속되지만 차량 병진 운동(Vehicle Translation)은 매우 작아지는 상태로 이어질 수 있다.

점착성 토양(Cohesive Soil)과 포화 토양(Saturated Soil)은 부착력(Adhesion), 소성 변형(Plastic Deformation), 간극수압(Pore-Water Pressure)이 반응에 영향을 미치기 때문에 서로 다른 파괴 특성(Failure Characteristics)을 나타낸다. 젖은 점토(Wet Clay)는 바퀴 주변에서 변형되고 트레드에 부착될 수 있으며, 포화된 세립질 토양(Saturated Fine-Grained Soil)은 특정 하중 조건에서 유효 강도(Effective Strength)가 감소할 수 있다. 이러한 효과는 침하와 견인력을 모두 변화시킬 수 있다. 건조 모래(Dry Sand)에 대해 보정된 모델을 이러한 환경에 직접 적용해서는 안 된다.

경사면 주행(Slope Traversal)은 지형을 따라 작용하는 중력 성분(Gravitational Force Component)을 극복해야 하므로 종방향 견인력 요구(Longitudinal Traction Demand)를 증가시킨다. 동시에 하중 이동(Load Transfer)은 개별 바퀴가 지지하는 수직력을 변화시킬 수 있다. 약한 경사면(Weak Slope)에서는 전단력 요구와 국부 침하의 결합된 효과가 토양 파괴를 유발할 수 있다. 따라서 신뢰성 있는 경사면 이동성 예측(Slope Mobility Prediction)은 지형 강도(Terrain Strength), 차량 형상(Vehicle Geometry), 하중 분포(Load Distribution)를 고려해야 한다.

다륜 차량(Multiwheel Vehicle)은 하중 분담(Load Sharing)과 반복적인 토양 교란을 통해 결합된 침하 및 견인 거동(Coupled Sinkage and Traction Behavior)을 나타낸다. 선행 바퀴(Leading Wheel)는 지반을 다져 후속 바퀴(Following Wheel)의 지지력을 개선할 수도 있지만, 과도한 전단으로 주행 흔적(Track)을 약화시킬 수도 있다. 따라서 4륜 및 6륜 구성(Four-Wheel and Six-Wheel Configuration)은 전체 차량 질량(Total Vehicle Mass)이 비슷하더라도 서로 다른 이동성 한계를 나타낼 수 있다. 현가장치 관절 운동(Suspension Articulation)과 개별 바퀴 토크 제어(Individual Wheel Torque Control)는 이러한 상호작용에 영향을 미친다.

변형 가능한 지형에서 스키드 조향(Skid Steering)은 종방향 및 횡방향 전단 변형(Longitudinal and Lateral Shear Deformation)을 동시에 발생시킨다. 선회하는 바퀴는 추진력을 생성하는 동시에 토양을 측면으로 밀어내어 저항을 증가시키고 접촉 영역(Contact Region)을 교란할 수 있다. 깊은 침하(Deep Sinkage)는 이러한 효과를 강화하여 상당한 요 저항(Yaw Resistance)을 발생시킬 수 있다. 단순화된 직진 견인 모델(Straight-Line Traction Model)은 추가적인 횡방향 토양 상호작용 모델(Lateral Soil Interaction Formulation) 없이는 이러한 조건을 충분히 예측할 수 없다.

동적 운행(Dynamic Operation)은 급격히 변화하는 바퀴 하중, 충격(Impact), 과도 미끄러짐(Transient Slip)을 통해 토양 파괴를 가속할 수 있다. 현가장치 운동(Suspension Motion)은 수직력을 재분배할 수 있으며, 갑작스러운 토크 명령(Torque Command)은 가용 강도를 초과하는 국부 전단응력(Localized Shear Stress)을 발생시킬 수 있다. 토양 반응(Soil Response)은 하중 속도(Loading Rate)와 함수 조건(Moisture Conditions)의 영향을 받을 수도 있다. 따라서 동적 이동성 모델(Dynamic Mobility Model)은 준정적 평형(Quasi-Static Equilibrium)과 과도 바퀴-토양 거동(Transient Wheel-Soil Behavior)을 구분해야 한다.

수치 이동성 해석(Numerical Mobility Analysis)은 압력-침하 관계(Pressure-Sinkage Relationship), 전단 변형 모델(Shear Deformation Model), 바퀴 접촉 형상(Wheel Contact Geometry)을 결합하여 지지력(Support Force), 견인력, 저항을 추정한다. 접촉 영역을 이산화(Discretization)하고 국부 응력(Local Stress)을 계산한 후 결과 힘을 적분(Integration)한다. 반복 해법(Iterative Solution)은 지정된 바퀴 하중과 미끄러짐 조건에서 평형 침하량을 결정할 수 있다. 보다 발전된 방법은 토양 파괴와 변화하는 지형 형상(Changing Terrain Geometry)을 포함할 수 있다.

실험적 검증(Experimental Validation)에는 바퀴 침하량, 미끄러짐률(Slip Ratio), 구동 토크(Driving Torque), 순견인력, 토양 변형에 대한 측정이 필요하다. 제어된 바퀴 시험(Controlled Wheel Test)은 점진적인 파괴(Progressive Failure)와 관련된 조건을 식별하기 위해 여러 하중과 지형 준비 조건(Terrain Preparation Conditions)을 포함해야 한다. 현장 시험(Field Trial)은 토양 층상 구조(Soil Layering), 함수량 변화(Moisture Variation), 반복적인 바퀴 통과(Repeated Wheel Passage) 등 실험실 모델에서 충분히 반영하지 못한 효과를 드러낼 수 있다. 이러한 결과를 비교하면 이동성 예측의 신뢰성을 개선할 수 있다.

이동성 저하(Mobility Degradation)의 초기 징후(Early Indicator)에는 침하량 증가, 미끄러짐 증가, 전진 속도 감소, 실제 이동량 증가 없이 상승하는 모터 전류(Motor Current)가 포함된다. 이러한 측정값은 지형 난이도(Terrain Difficulty)와 잠재적인 주행 불능 위험(Immobilization Risk)을 온라인으로 추정(Online Estimation)하는 데 활용할 수 있다. 제어기(Controller)는 토크 감소, 속도 조정, 바퀴 구동력 재분배(Wheel Effort Redistribution), 대체 경로 선택(Alternative Route Selection)으로 대응할 수 있다. 부적절한 제어 동작(Control Action)은 토양 교란을 악화시킬 수 있으므로 이러한 개입에는 검증이 필요하다.

토양 특성(Soil Properties)은 공간적으로 변화하고 로봇 운행 중에도 달라질 수 있으므로 불확실성 분석(Uncertainty Analysis)이 필요하다. 공칭 점착력(Nominal Cohesion), 내부마찰각(Friction Angle), 압력-침하 매개변수(Pressure-Sinkage Parameters)에 기반한 예측은 국부적으로 약한 영역(Weak Localized Region)을 충분히 반영하지 못할 수 있다. 가능한 토양 조건(Plausible Soil Conditions)의 범위를 평가하면 이동성 한계에 대한 보다 보수적인 추정(Conservative Estimate)을 제공할 수 있다. 이러한 추정값은 적재 하중 제한(Payload Restriction), 바퀴 선정(Wheel Selection), 경로 계획(Route Planning), 운용 안전 여유(Operational Safety Margin)를 결정하는 데 활용할 수 있다.

바퀴 침하, 견인력, 토양 파괴는 변형 가능한 지형에서 바퀴형 로봇(Wheeled Robot)의 실질적인 이동성 경계(Practical Mobility Boundary)를 공동으로 결정한다. 성공적인 운행을 위해서는 충분한 지반 지지(Ground Support), 적절한 전단 기반 추진력(Shear-Generated Thrust), 가용 추진 능력(Available Propulsion Capability)보다 낮은 저항 수준이 확보되어야 한다. 지반역학 모델(Terramechanics Model)을 바퀴 설계(Wheel Design), 하중 관리(Load Management), 미끄러짐 제어(Slip Control), 현장 검증(Field Validation)과 통합하면 실외 로봇 이동성(Outdoor Robotic Mobility)을 체계적으로 개선할 수 있다.

## 04.07 Small Wheel Terramechanics and Model Limits

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

소형 바퀴 지반역학(Small-Wheel Terramechanics)은 소형 로봇 바퀴(Compact Robotic Wheel)와 변형 가능한 지반(Deformable Ground) 사이의 상호작용을 연구하는 분야로, 기존 차량 규모 모델(Vehicle-Scale Model)의 신뢰성이 낮아질 수 있는 조건을 다룬다. 소형 바퀴(Small Wheel)는 질량(Mass), 설치 공간(Packaging Volume), 구동계 요구사항(Drivetrain Requirements)을 줄일 수 있어 경량 자율 로봇(Lightweight Autonomous Robot)에 널리 사용된다. 그러나 제한된 반경(Radius)과 접촉 치수(Contact Dimensions)로 인해 침하(Sinkage), 견인력 발달(Traction Development), 장애물 민감도(Obstacle Sensitivity), 토양 파괴(Soil Failure)와 관련된 고유한 문제가 발생한다.

고전적인 지반역학 모델(Classical Terramechanics Model)은 주로 농업용 차량(Agricultural Vehicle), 군용 차량(Military Vehicle), 오프로드 차량(Off-Road Vehicle)의 실험을 기반으로 개발되었다. 이러한 모델은 비교적 균일한 토양 연속체(Soil Continuum), 명확하게 형성된 접촉 영역(Contact Region), 측정 가능한 압력-침하 거동(Pressure-Sinkage Behavior)을 가정하는 경우가 많다. 이를 소형 로봇 바퀴에 적용하면 기하학적 축척(Geometric Scaling)과 토양 입자 치수(Soil Particle Dimensions)로 인해 모델 매개변수(Model Parameters)를 식별할 당시의 조건이 충족되지 않을 수 있다.

바퀴 반경(Wheel Radius)은 접촉 표면(Contact Surface)의 곡률(Curvature)과 토양 접촉의 각도 범위(Angular Extent)를 결정하므로 중요한 축척 매개변수(Scaling Parameter)이다. 동일한 절대 침하량(Absolute Sinkage)에서 작은 바퀴는 더 큰 침하량 대 반경 비율(Sinkage-to-Radius Ratio)을 경험한다. 이는 접촉 형상(Contact Geometry), 응력 방향(Stress Orientation), 지형에 묻히는 바퀴의 비율을 변화시킨다. 따라서 소형 바퀴는 절대 관입 깊이(Absolute Penetration Depth)가 작아 보이더라도 상당한 저항(Resistance)을 경험할 수 있다.

무차원 침하비(Dimensionless Sinkage Ratio) z/r은 상대 관입(Relative Penetration)을 평가하는 유용한 지표이며, 여기서 z는 침하량을, r은 바퀴 반경을 나타낸다. 침하 깊이가 동일한 두 바퀴라도 반경이 크게 다르면 이동성 조건(Mobility Conditions)이 매우 달라질 수 있다. 높은 상대 침하량(Relative Sinkage)은 토양 변위(Soil Displacement)를 증가시키고 유효 지상고(Effective Ground Clearance)를 감소시킬 수 있다. 따라서 서로 다른 크기의 로봇 바퀴를 비교할 때 정규화된 관입량(Normalized Penetration)을 평가하는 것이 중요하다.

바퀴 폭(Wheel Width)은 접촉 압력(Contact Pressure)이 하중 분포(Load Distribution)와 지지 영역(Supporting Region)의 형상에 따라 달라지므로 또 다른 축척 효과(Scaling Effect)를 발생시킨다. 좁은 바퀴(Narrow Wheel)는 비교적 작은 하중을 지지하더라도 응력을 집중시켜 약한 토양(Weak Soil)에 깊이 관입할 수 있다. 폭을 증가시키면 지지 성능(Support Performance)이 개선될 수 있지만, 그 효과는 토양 강도(Soil Strength)와 바퀴 구조(Wheel Construction)에 따라 달라진다. 따라서 소형 바퀴 설계에서는 반경, 폭, 하중, 접촉 변형(Contact Deformation)을 동시에 고려해야 한다.

베커 압력-침하 관계(Bekker Pressure-Sinkage Relationship)는 변형 가능한 지형(Deformable Terrain)에서 관입량을 추정하는 데 자주 사용된다. 그러나 이 관계의 계수(Coefficients)는 경험적으로 결정되며 보정 시험(Calibration Test)에 사용한 시험판(Test Plate)의 치수에 영향을 받을 수 있다. 대형 시험판에서 얻은 계수를 좁은 로봇 바퀴에 직접 적용하면 체계적인 오차(Systematic Error)가 발생할 수 있다. 가정한 압력-침하 법칙(Pressure-Sinkage Law)이 여전히 적절한지 평가하려면 대표적인 시험판 크기(Representative Plate Size) 또는 직접적인 바퀴 실험(Direct Wheel Experiment)이 필요하다.

고전적인 베커 공식(Classical Bekker Formulation)에는 압력 발달(Pressure Development)에 대한 기하학적 효과(Geometric Effect)를 설명하기 위한 폭 의존 항(Width-Dependent Term)이 포함되어 있다. 그러나 이 항이 임의로 작은 치수(Arbitrarily Small Dimensions)에서도 정확한 예측을 보장하지는 않는다. 바퀴 폭이 토양 덩어리(Soil Aggregate)나 표면 불규칙성(Surface Irregularity)의 크기에 가까워지면 연속적인 지지 매질(Continuous Supporting Medium)에 대한 가정이 의심스러워진다. 따라서 모델 유효성(Model Validity)은 방정식만으로 추론하기보다 실험적으로 확인해야 한다.

바퀴 치수가 감소할수록 토양 입자 크기(Soil Particle Size)의 중요성이 커진다. 대형 차량 바퀴(Large Vehicle Wheel)는 일반적으로 접촉 영역에서 많은 입자와 상호작용하므로 평균화된 재료 특성(Averaged Material Properties)으로 지반을 표현할 수 있다. 반면 소형 바퀴는 개별 돌(Individual Stone), 굵은 입자(Coarse Grain), 다져진 토양 덩어리(Compacted Aggregate)와 접촉할 수 있으며, 이러한 요소가 국부적인 힘 전달(Local Force Transmission)을 지배할 수 있다. 이러한 이산적 상호작용(Discrete Interaction)은 불규칙한 침하, 갑작스러운 저항 변화, 간헐적인 견인력 상실(Intermittent Loss of Traction)을 발생시킬 수 있다.

유용한 축척 지표(Scaling Measure)는 대표적인 토양 입자 직경(Characteristic Soil Particle Diameter)과 바퀴 반경 또는 접촉 길이(Contact Length) 사이의 비율이다. 이 비율이 증가할수록 개별 입자의 형상(Particle Geometry)이 더 큰 영향을 미치며 연속체 가정(Continuum Assumption)의 대표성이 감소한다. 입자 형상(Particle Shape), 충전 상태(Packing), 함수 상태(Moisture), 바퀴 구조도 영향을 미치므로 유효한 모델과 유효하지 않은 모델을 구분하는 보편적인 임계값(Universal Threshold)은 존재하지 않는다. 적용 대상별 한계(Application-Specific Limit)를 설정하려면 실험적 근거(Experimental Evidence)가 필요하다.

야노시-하나모토 전단 변형 모델(Janosi-Hanamoto Shear Deformation Model)은 견인력 발현(Traction Mobilization)을 제어하는 특성 전단 변위 매개변수(Characteristic Shear Displacement Parameter)를 도입한다. 소형 바퀴에서는 가용 접촉 길이(Available Contact Length)가 이 매개변수와 비슷할 수 있어 토양이 접촉 영역을 벗어나기 전에 누적되는 변위가 제한된다. 그 결과 바퀴가 가용 전단강도(Available Shear Strength)를 완전히 발현하지 못할 수 있다. 이러한 효과는 충분한 전단 발달(Extensive Shear Development)을 가정하는 모델에 비해 예측 견인력(Predicted Traction)을 감소시킬 수 있다.

바퀴 미끄러짐(Wheel Slip)은 약한 지반에서 회전 속도(Rotational Speed)와 차량 병진 운동(Vehicle Translation)이 크게 달라질 수 있으므로 소형 바퀴의 견인력을 더욱 복잡하게 만든다. 미끄러짐이 증가하면 초기에는 발현된 전단 저항(Mobilized Shear Resistance)이 증가할 수 있지만, 과도한 미끄러짐(Excessive Slip)은 토양을 교란하고 바퀴 자국(Rut)을 깊게 만들 수 있다. 그 결과 저항이 유효 추진력(Useful Thrust)보다 빠르게 증가할 수 있다. 지상고가 제한된 소형 로봇은 모터가 최대 토크 능력(Maximum Torque Capability)에 도달하기 전에 주행 불능(Immobilization) 상태에 빠질 수 있다.

웡 유형 바퀴-토양 상호작용 모델(Wong-Type Wheel-Soil Interaction Model)은 접촉 호(Contact Arc)를 따라 수직응력(Normal Stress)과 전단응력(Shear Stress)을 적분한다. 이를 소형 바퀴에 적용하려면 가정한 응력 분포(Stress Distribution)와 접촉 경계(Contact Boundaries)를 신중하게 검토해야 한다. 접촉 영역이 짧거나 매우 불규칙하면 최대 응력 위치(Maximum Stress Location), 진입각(Entry Angle), 이탈각(Exit Angle)을 식별하기 어려울 수 있다. 따라서 단순화된 각도별 응력 분포(Angular Stress Profile)는 근사적인 예측만 제공할 수 있다.

강체 바퀴 가정(Rigid-Wheel Assumption) 역시 잠재적인 한계이다. 많은 소형 로봇은 고무(Rubber), 폴리우레탄(Polyurethane), 폼 충전 타이어(Foam-Filled Tire), 유연한 타이어(Compliant Tire)를 사용하기 때문이다. 타이어 변형(Tire Deformation)은 접촉 패치(Contact Patch)를 변화시키고 토양 침하와 독립적으로 응력을 재분배할 수 있다. 모든 수직 변위(Vertical Displacement)를 지반 변형(Ground Deformation)에 기인한다고 가정하는 모델은 토양 관입량(Soil Penetration)을 과대평가할 수 있다. 타이어 유연성(Tire Compliance)과 지형 유연성(Terrain Compliance)이 모두 상당한 영향을 미치는 경우 두 요소를 분리해야 한다.

소형 바퀴는 국부적인 지형 형상(Localized Terrain Geometry)에 특히 민감하다. 돌(Stones), 나무뿌리(Roots), 자갈(Gravel), 얕은 바퀴 자국(Shallow Rut)도 바퀴 반경에 비해 상당한 크기의 장애물(Obstacle)이 될 수 있다. 이로 인해 발생하는 접촉력(Contact Force)은 매끄러운 변형 가능 지반(Smooth Deformable Ground)에 대해 예측한 값과 크게 다를 수 있다. 따라서 지형에 바퀴 치수와 비슷한 크기의 특징 요소(Terrain Features)가 존재한다면 지반역학 모델(Terramechanics Model)을 기하학적 장애물 해석(Geometric Obstacle Analysis)과 결합해야 한다.

소형 바퀴가 반경에 비해 깊이 관입하면 다짐 저항(Compaction Resistance)과 불도징 저항(Bulldozing Resistance)이 중요해질 수 있다. 바퀴는 접촉 영역 전방으로 토양을 밀어내어 추진력을 소비하는 저항 쐐기(Resisting Wedge)를 형성할 수 있다. 이러한 토양 이동(Material Displacement)을 무시하면 기존 다짐 공식(Conventional Compaction Formula)이 전체 저항(Total Resistance)을 과소평가할 수 있다. 정확한 예측을 위해서는 지표면 아래 변형(Subsurface Deformation)과 바퀴 주변의 토양 이동(Soil Movement)을 모두 고려해야 한다.

차량 질량(Vehicle Mass)이 작다고 해서 연약 지형 이동성(Soft-Terrain Mobility)이 자동으로 우수해지는 것은 아니다. 경량 로봇(Lightweight Robot)은 전체 하중(Total Load)이 작지만, 좁은 바퀴와 제한된 접촉 면적(Contact Area)으로 인해 높은 국부 압력(Local Pressure)이 발생할 수 있다. 또한 질량 감소는 일부 표면에서 마찰 견인력(Frictional Traction)을 발생시키는 데 필요한 수직력(Normal Force)을 제한한다. 이동성 성능(Mobility Performance)은 질량만이 아니라 하중, 접촉 형상, 토양 강도, 저항 사이의 관계에 따라 결정된다.

소형 로봇은 비교적 강성이 높은 현가장치(Stiff Suspension)를 사용하는 경우가 많고 바퀴 하중(Wheel Loading)이 빠르게 변화할 수 있으므로 동적 효과(Dynamic Effects)가 두드러질 수 있다. 개별 돌이나 표면 불규칙성과 접촉하면 충격(Impact)과 일시적인 지지력 상실(Temporary Loss of Support)이 발생할 수 있다. 이러한 현상은 견인력을 변화시키고 바퀴 속도 변동(Wheel Speed Fluctuation)을 유발할 수 있다. 준정적 지반역학 모델(Quasi-Static Terramechanics Model)은 추가적인 차량 동역학(Vehicle Dynamics) 없이 이러한 과도 상호작용(Transient Interaction)을 완전히 설명할 수 없다.

다륜 구성(Multiwheel Arrangement)은 차량 하중을 분산하여 지지 성능을 개선할 수 있지만, 실제 효과는 바퀴의 지면 접촉 상태(Wheel Contact)에 따라 달라진다. 불균일한 지형(Uneven Terrain)에서는 일부 바퀴의 하중이 작아지거나 일시적으로 공중에 떠서 나머지 바퀴에 압력이 집중될 수 있다. 선행 바퀴(Leading Wheel)는 후속 바퀴(Following Wheel)가 경험하는 토양 조건을 변화시킬 수도 있다. 따라서 소형 4륜 및 6륜 로봇(Small Four-Wheel and Six-Wheel Robot)은 개별 바퀴 예측만이 아니라 차량 수준의 하중 분포 해석(Vehicle-Level Load Distribution Analysis)이 필요하다.

스키드 조향(Skid Steering)은 소형 로봇이 좌우 바퀴에 서로 다른 속도를 부여하여 회전하는 경우가 많기 때문에 추가적인 문제를 발생시킨다. 이러한 조향 방식은 종방향 및 횡방향 토양 변형(Longitudinal and Lateral Soil Deformation)을 동시에 발생시켜 선회 저항(Turning Resistance)과 바퀴 자국 형성(Rut Formation)을 증가시킬 수 있다. 좁은 접촉 영역과 국부적인 토양 파괴(Localized Soil Failure)는 선회 거동(Turning Behavior)의 예측을 어렵게 만든다. 직진 지반역학 모델(Straight-Line Terramechanics Model)을 스키드 조향 성능(Skid-Steering Performance)의 완전한 설명으로 사용해서는 안 된다.

수치 해석 방법(Numerical Methods)은 국부 접촉 형상(Local Contact Geometry)과 공간적으로 변화하는 토양 특성(Spatially Varying Soil Properties)을 표현하여 예측을 개선할 수 있다. 유한요소법(Finite Element Method)은 연속체 변형(Continuum Deformation)을 설명하며, 이산요소법(Discrete Element Method)은 개별 토양 입자(Individual Soil Particle)와 입자 간 상호작용(Particle Interaction)을 표현할 수 있다. 이러한 방법은 계산 비용(Computational Cost)이 높고 신중한 매개변수 보정(Parameter Calibration)이 필요하다. 재료 특성(Material Properties)이나 경계 조건(Boundary Conditions)이 정확하지 않다면 모델이 복잡해져도 정확성이 보장되지는 않는다.

모델 선정(Model Selection)은 토양 변형, 타이어 유연성, 개별 장애물(Discrete Obstacle), 동적 하중(Dynamic Loading)의 상대적 중요성(Relative Importance)을 반영해야 한다. 균일한 세립질 지형(Uniform Fine-Grained Terrain)에서는 경험적 지반역학 방정식(Empirical Terramechanics Equation)만으로도 초기 크기 선정(Preliminary Sizing)에 충분할 수 있다. 굵은 자갈(Coarse Gravel)과 불규칙한 표면(Irregular Surface)에서는 더 상세한 접촉 모델(Contact Model)이나 입자 기반 모델(Particle-Based Model)이 필요할 수 있다. 혼합 접근법(Hybrid Approach)은 단순한 해석적 예측(Analytical Prediction)과 실험적으로 도출한 보정 계수(Correction Factor)를 결합할 수 있다.

실험적 검증(Experimental Validation)은 목표 로봇(Intended Robot)을 대표하는 바퀴 치수, 하중, 속도, 토양 준비 조건(Soil Preparation Conditions)을 사용해야 한다. 침하량, 미끄러짐(Slip), 토크(Torque), 순견인력(Drawbar Pull), 바퀴 자국 형상(Rut Geometry)을 측정하면 체계적인 예측 오차(Systematic Prediction Error)를 확인할 수 있다. 여러 바퀴 직경(Wheel Diameter)과 폭을 대상으로 시험하면 축척 효과(Scaling Effects)를 식별하는 데 도움이 된다. 개별 입자나 국부적인 토양 변화(Local Soil Variation)가 상당한 측정값 산포(Measurement Scatter)를 발생시키는 경우 반복 시험(Repeated Trial)이 특히 중요하다.

불확실성 분석(Uncertainty Analysis)은 매개변수 불확실성(Parameter Uncertainty)과 구조적 모델 한계(Structural Model Limitation)를 구분해야 한다. 매개변수 불확실성은 알려지지 않은 토양 계수(Soil Coefficient)나 마찰 특성(Friction Property)과 관련되며, 구조적 한계는 가정한 물리적 메커니즘(Physical Mechanism)이 실제 접촉 거동(Actual Contact Behavior)을 나타내지 못할 때 발생한다. 경험적 계수(Empirical Coefficient)를 조정하는 것만으로 근본적으로 부적절한 모델을 항상 수정할 수 있는 것은 아니다. 엔지니어는 각 수식(Formulation)의 신뢰성이 유지되는 운행 조건(Operating Conditions)을 식별해야 한다.

소형 바퀴 지반역학은 토양역학(Soil Mechanics), 접촉 형상, 바퀴 구조, 실험적 근거(Experimental Evidence)를 결합하는 축척 인식 공학 접근법(Scale-Aware Engineering Approach)이 필요하다. 고전적인 모델(Classical Model)은 침하와 견인력을 이해하는 데 여전히 유용하지만, 소형 로봇 플랫폼(Compact Robotic Platform)에 적용하기 전에 가정을 검토해야 한다. 신뢰성 있는 이동성 예측(Reliable Mobility Prediction)은 대표적인 보정(Representative Calibration), 명시적인 모델 유효성 한계(Model Validity Limits), 실제 운행에서 예상되는 지형 조건(Terrain Conditions)에 대한 검증에 달려 있다.

## 04.08 Terramechanics Parameter Identification

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

지반역학 매개변수 식별(Terramechanics Parameter Identification)은 바퀴-지면 상호작용(Wheel-Ground Interaction)을 예측하는 데 필요한 토양 특성(Soil Properties)과 경험적 계수(Empirical Coefficients)를 결정하는 과정이다. 이러한 매개변수는 하중 작용 시 압력-침하 거동(Pressure-Sinkage Behavior), 전단강도(Shear Strength), 변형(Deformation), 저항(Resistance)을 설명한다. 신뢰성 있는 매개변수 식별은 이론적 이동성 모델(Theoretical Mobility Model)과 측정 가능한 지형 거동(Measurable Terrain Behavior)을 연결한다. 대표성 있는 매개변수가 없다면 수학적으로 정교한 모델이라도 견인력(Traction)과 침하(Sinkage)에 대해 잘못된 예측을 생성할 수 있다.

매개변수 식별은 목표 지형(Intended Terrain), 바퀴 구성(Wheel Configuration), 운행 조건(Operating Conditions)을 정의하는 것에서 시작한다. 토양 조직(Soil Texture), 밀도(Density), 함수량(Moisture Content), 다짐 이력(Compaction History), 입자 분포(Particle Distribution)는 측정된 반응에 영향을 미친다. 바퀴 직경(Wheel Diameter), 폭(Width), 수직 하중(Normal Load), 속도(Speed), 미끄러짐(Slip)도 고려해야 한다. 특정 조건에서 얻은 매개변수 집합(Parameter Set)을 다른 지형 상태(Terrain State)나 로봇 플랫폼(Robotic Platform)에도 자동으로 유효하다고 간주해서는 안 된다.

베커 압력-침하 모델(Bekker Pressure-Sinkage Model)은 일반적으로 점착성 변형 계수(Cohesive Deformation Modulus), 마찰성 변형 계수(Frictional Deformation Modulus), 침하 지수(Sinkage Exponent)를 사용한다. 기존 공식은 p = (kc/b + kphi)z\^n으로 표현되며, 여기서 p는 압력(Pressure), b는 시험판 폭(Plate Width), z는 관입 깊이(Penetration Depth)를 나타낸다. 계수 kc, kphi, n은 실험적으로 결정된다. 이러한 계수의 수치값은 토양 준비 상태(Soil Preparation), 측정 형상(Measurement Geometry), 조사한 관입 범위(Penetration Range)에 따라 달라진다.

시험판 관입 시험(Plate Penetration Testing)은 압력-침하 특성(Pressure-Sinkage Characteristics)을 식별하는 실용적인 방법을 제공한다. 강체 시험판(Rigid Plate)을 준비된 토양에 압입하면서 관입 깊이와 작용 수직력(Applied Normal Force)을 기록한다. 측정된 힘을 시험판 면적(Plate Area)으로 나누면 평균 압력(Average Pressure)을 구할 수 있다. 여러 시험판 폭을 사용하는 시험은 폭 의존 계수(Width-Dependent Coefficients)를 구분하는 데 도움이 되며, 반복 하중(Repeated Loading)은 변동성과 토양 구조(Soil Structure)의 잠재적인 변화를 보여준다.

침하 지수는 측정된 압력-깊이 곡선(Pressure-Depth Curve)을 선택한 경험적 관계(Empirical Relationship)에 적합시켜 추정할 수 있다. 매개변수들이 서로 상호작용하고 측정 잡음(Measurement Noise)이 결과에 영향을 미치므로 비선형 회귀(Nonlinear Regression)가 일반적으로 사용된다. 로그 변환(Logarithmic Transformation)은 초기 분석(Preliminary Analysis)을 단순화할 수 있지만 오차 가중치(Error Weighting)를 변화시킬 수 있다. 최종 매개변수 추정(Final Parameter Estimation)에서는 원래 측정 척도(Original Measurement Scale)와 물리적으로 의미 있는 매개변수 경계(Parameter Bounds)를 고려해야 한다.

kc와 kphi를 개별적으로 식별하려면 시험판 폭에 충분한 변화가 있어야 한다. 단일 폭(Single Width)은 주로 두 계수의 결합된 기여(Combined Contribution)를 제한하기 때문이다. 여러 폭을 사용하더라도 실험 범위(Experimental Range)가 좁으면 매개변수 상관관계(Parameter Correlation)가 상당히 남을 수 있다. 이는 서로 다른 계수 조합(Coefficient Combinations)이 유사한 예측을 생성하는 식별 가능성 문제(Identifiability Problem)를 발생시킨다. 따라서 실험 설계(Experimental Design)는 단순히 표본 수(Sample Count)를 늘리는 것보다 독립적인 정보(Independent Information)를 최대화해야 한다.

전단강도 매개변수(Shear Strength Parameters)는 일반적으로 직접 전단 시험(Direct Shear Test), 삼축 시험(Triaxial Test), 특수 토양 측정 장치(Specialized Soil Measurement Device)를 이용하여 결정한다. 모어-쿨롱 관계(Mohr-Coulomb Relationship)는 점착력(Cohesion)과 내부마찰각(Internal Friction Angle)을 통해 최대 전단강도(Peak Shear Strength)를 표현한다. 이러한 특성은 유효 수직응력(Effective Normal Stress), 배수 조건(Drainage Conditions), 토양 상태(Soil State)에 따라 달라진다. 실험실 시편(Laboratory Specimen)에서 얻은 매개변수는 실제 로봇 바퀴 아래에서 경험하는 하중 조건과 비교하여 확인해야 한다.

야노시-하나모토 모델(Janosi-Hanamoto Model)은 전단응력(Shear Stress)이 한계값(Limiting Value)에 얼마나 빠르게 접근하는지를 제어하는 전단 변형 계수(Shear Deformation Modulus)를 도입한다. 이를 식별하려면 알려진 수직 하중 조건에서 가해진 전단 변위(Imposed Shear Displacement)에 따른 전단력(Shear Force)을 측정해야 한다. 측정된 곡선은 지수형 전단 발현 관계(Exponential Mobilization Relationship)에 적합시킬 수 있다. 신뢰성 있는 추정을 위해서는 초기 강성(Initial Stiffness)과 극한 전단 저항(Ultimate Shear Resistance)을 구분할 수 있을 만큼 충분한 변위 범위(Displacement Coverage)가 필요하다.

전단 시험(Shear Testing)에서는 토양 교란(Soil Disturbance)과 최대 강도(Peak Strength) 및 잔류 강도(Residual Strength)의 차이를 고려해야 한다. 조밀한 입상 재료(Dense Granular Material)는 뚜렷한 최대 저항 이후 연화(Softening)를 나타낼 수 있으며, 느슨한 토양(Loose Soil)은 강도를 더 점진적으로 발현할 수 있다. 단일 지수 모델(Single Exponential Model)이 모든 반응을 재현하지는 못할 수 있다. 체계적인 편차(Systematic Deviation)가 발생하면 비현실적인 매개변수 값을 강제로 적용하기보다 선택한 구성 관계(Constitutive Relationship)를 재검토해야 한다.

바퀴 기반 시험(Wheel-Based Testing)은 실제적인 접촉 형상(Realistic Contact Geometry)에서 매개변수를 식별하는 통합적인 방법을 제공한다. 계측 바퀴(Instrumented Wheel)는 수직 하중, 구동 토크(Driving Torque), 순견인력(Drawbar Pull), 침하량, 회전 속도(Rotational Speed), 전진 속도(Forward Velocity)를 측정할 수 있다. 이러한 관측값은 압력 분포(Pressure Distribution), 전단 발현(Shear Mobilization), 주행 저항(Motion Resistance)의 결합된 효과를 반영한다. 그러나 통합된 바퀴 측정값에서 개별 토양 매개변수(Individual Soil Parameters)를 분리하는 것은 어려울 수 있다.

역매개변수 식별(Inverse Parameter Identification)은 측정된 바퀴 거동(Measured Wheel Behavior)과 수치 예측(Numerical Prediction) 사이의 차이를 최소화하여 모델 계수(Model Coefficients)를 추정한다. 목적함수(Objective Function)는 침하량, 토크, 순견인력, 미끄러짐 의존 견인력(Slip-Dependent Traction)의 오차를 결합할 수 있다. 최적화 알고리즘(Optimization Algorithm)은 예측 반응이 관측값과 일치할 때까지 매개변수를 조정한다. 측정량마다 단위(Units), 불확실성(Uncertainty), 민감도(Sensitivity)가 다르므로 적절한 가중치(Weighting)가 필요하다.

최적화된 값을 물리적인 토양 특성으로 해석하기 전에 매개변수 식별 가능성(Parameter Identifiability)을 평가해야 한다. 여러 매개변수가 서로 보상하여 거의 동일한 견인력 예측(Traction Prediction)을 생성할 수 있다. 민감도 분석(Sensitivity Analysis)은 어떤 관측값이 각 계수를 제한하는지 보여줄 수 있다. 상관관계가 높은 매개변수를 구분하고 모호성(Ambiguity)을 줄이기 위해 서로 다른 하중, 바퀴 폭, 미끄러짐률(Slip Ratio)에서 추가 시험이 필요할 수 있다.

실험적 불확실성(Experimental Uncertainty)은 힘 센서(Force Sensor), 변위 측정(Displacement Measurement), 토양 준비, 정렬(Alignment), 환경 변화(Environmental Variation)에서 발생한다. 보정 오차(Calibration Error)는 전체 데이터 집합(Dataset)에 편향(Bias)을 발생시킬 수 있으며, 무작위 변동(Random Fluctuation)은 반복 시험 간 산포(Scatter)를 발생시킨다. 측정 불확실성(Measurement Uncertainty)은 매개변수 추정값에 전파되어야 한다. 신뢰구간(Confidence Interval)이나 가능한 매개변수 범위(Plausible Parameter Range)를 보고하는 것이 단일 적합값(Fitted Value)만 제시하는 것보다 더 유용한 공학적 근거(Engineering Evidence)를 제공한다.

토양 준비(Soil Preparation)는 명목상 동일한 시료(Nominally Identical Sample)라도 서로 다른 밀도와 함수량 분포(Density and Moisture Distribution)를 형성할 수 있기 때문에 특히 중요하다. 다짐 절차(Compaction Procedure), 충전 방법(Filling Method), 안정화 시간(Settling Time), 이전 바퀴 통과(Previous Wheel Passage)는 기계적 반응(Mechanical Response)에 영향을 미친다. 통제된 준비 절차(Controlled Preparation Protocol)는 반복성(Repeatability)을 개선하지만 현장 토양(Field Soil)이 실험실 조건(Laboratory Conditions)과 정확히 일치하는 경우는 드물다. 따라서 매개변수 데이터베이스(Parameter Database)에는 수치값과 함께 준비 이력(Preparation History)과 환경 조건(Environmental Conditions)을 기록해야 한다.

함수량(Moisture Content)은 토양 점착력(Soil Cohesion), 마찰 거동(Frictional Behavior), 강성(Stiffness), 변형 저항(Deformation Resistance)을 변화시킨다. 불포화 토양(Unsaturated Soil)에서는 모관 흡수력(Matric Suction)이 겉보기 강도(Apparent Strength)에 기여할 수 있으며, 포화(Saturation)는 특정 배수 조건에서 유효응력(Effective Stress)을 감소시킬 수 있다. 한 가지 함수 상태(Moisture State)에서 식별한 매개변수는 강우(Rainfall) 이후 신뢰성이 낮아질 수 있다. 현장 중심 이동성 모델(Field-Oriented Mobility Model)은 함수량 의존 변동성(Moisture-Dependent Variability)과 토양 상태 변화를 고려해야 한다.

토양 반응이 시간(Time), 배수(Drainage), 입자 재배열(Particle Rearrangement)에 의존하는 경우 하중 속도(Loading Rate)도 매개변수 식별에 영향을 미친다. 특히 포화된 세립질 토양(Saturated Fine-Grained Soil)에서는 빠른 관입(Rapid Penetration)이 느린 하중 작용(Slow Loading)과 다른 힘-변위 곡선(Force-Displacement Curve)을 생성할 수 있다. 바퀴 운행은 회전(Rotation)과 미끄러짐을 통해 추가적인 과도 효과(Transient Effects)를 발생시킨다. 따라서 시험 속도(Testing Rate)는 목표 운행 영역(Intended Operating Regime)을 대표하도록 선택하거나 모델의 한계(Model Limitations)를 명시적으로 정의해야 한다.

소형 로봇 바퀴(Small Robotic Wheel)는 기존 시험판 시험(Conventional Plate Test)이 실제 접촉 치수(Contact Dimensions)를 재현하지 못할 수 있으므로 특별한 주의가 필요하다. 토양 입자나 표면 불규칙성(Surface Irregularities)이 접촉 영역에 비해 크면 연속체 기반 매개변수(Continuum-Based Parameters)의 대표성이 감소할 수 있다. 직접 바퀴 시험(Direct Wheel Testing)은 축척 의존 편차(Scale-Dependent Discrepancy)를 식별하는 데 도움이 된다. 예측 정확도(Prediction Accuracy)를 확인하지 않고 크기가 크게 다른 바퀴 사이에 매개변수를 이전해서는 안 된다.

매개변수 추정(Parameter Estimation)은 지형 감지(Terrain Sensing)와 온라인 차량 관측값(Online Vehicle Observations)을 포함할 수도 있다. 바퀴 속도(Wheel Speed), 모터 전류(Motor Current), 관성 측정(Inertial Measurement), 침하 추정값(Sinkage Estimate), 차량 운동(Vehicle Motion)은 지형 저항(Terrain Resistance)에 대한 간접적인 근거를 제공한다. 재귀 추정 방법(Recursive Estimation Method)은 로봇이 이동하는 동안 선택된 매개변수를 갱신할 수 있다. 그러나 센서 잡음(Sensor Noise), 알려지지 않은 적재 하중 변화(Unknown Payload Changes), 제한된 가진(Limited Excitation)은 여러 토양 특성의 동시 식별(Simultaneous Identification)을 어렵게 만들 수 있다.

베이지안 식별(Bayesian Identification)은 사전 매개변수 지식(Prior Parameter Knowledge)과 새로운 실험적 근거(Experimental Evidence)를 결합하는 체계를 제공한다. 이 방법은 하나의 계수 집합만 반환하는 대신 불확실성을 나타내는 확률분포(Probability Distribution)를 추정한다. 이러한 분포를 이동성 모델(Mobility Model)에 전파하여 견인력, 침하량, 저항의 예측 범위(Prediction Range)를 산출할 수 있다. 결과의 유용성은 현실적인 사전 가정(Prior Assumptions)과 적절한 측정 오차 모델(Measurement Error Model)에 따라 달라진다.

검증(Validation)에는 매개변수 적합(Parameter Fitting)에 사용하지 않은 관측값을 사용해야 한다. 하나의 바퀴 하중이나 토양 준비 조건에서 보정한 모델은 목표 적용 범위(Intended Application Range) 내의 추가 조건에서 시험해야 한다. 보정 데이터(Calibration Data)와 일치한다는 사실만으로 예측 능력(Predictive Capability)이 입증되는 것은 아니다. 독립적인 검증(Independent Validation)은 식별된 매개변수가 이전 가능한 토양 거동(Transferable Soil Behavior)을 나타내는지, 아니면 단순히 모델링 오차(Modeling Error)를 보상하는지 밝혀준다.

모델 불일치(Model Discrepancy)는 측정 잡음과 매개변수 불확실성과 구분해야 한다. 예측 거동과 측정 거동 사이에 지속적인 불일치(Persistent Mismatch)가 발생하면 불도징(Bulldozing), 타이어 변형(Tire Deformation), 점진적인 토양 파괴(Progressive Soil Failure)와 같은 누락된 메커니즘(Missing Mechanism)이 존재할 수 있다. 계수를 조정하면 근본적인 물리 현상(Underlying Physics)을 수정하지 않고도 수치적 일치도(Numerical Agreement)를 개선할 수 있다. 진단적 잔차 분석(Diagnostic Residual Analysis)은 재보정(Recalibration)과 모델 수정(Model Modification) 중 무엇이 적절한지 결정하는 데 도움이 된다.

체계적인 매개변수 데이터베이스(Structured Parameter Database)는 식별된 모든 계수 집합을 토양 분류(Soil Classification), 함수량, 밀도, 시험 형상(Test Geometry), 하중 조건(Loading Conditions), 보정 방법(Calibration Method)과 연결해야 한다. 측정 불확실성, 검증 결과(Validation Results), 적용 가능한 모델 가정(Model Assumptions)도 기록해야 한다. 이러한 추적성(Traceability)은 실험 간 비교를 지원하고 부적절한 매개변수 재사용(Parameter Reuse)을 방지한다. 모델과 식별 절차(Identification Procedures)가 발전하는 경우 버전 관리(Version Control)가 유용하다.

공학적 현장 적용(Engineering Deployment)에서 식별된 매개변수는 바퀴 치수(Wheel Dimensions), 적재 하중 한계(Payload Limits), 모터 용량 선정(Motor Sizing), 지형 통과 가능성(Terrain Traversability)에 관한 의사결정을 지원해야 한다. 민감도 연구(Sensitivity Study)는 특정 계수의 불확실성이 이러한 결정에 실질적인 영향을 미치는지 판단할 수 있다. 가능한 매개변수 범위에서 예측이 안정적이라면 추가 시험의 이점은 제한적일 수 있다. 결과가 매우 민감하다면 목표 지향적 실험(Targeted Experiment)을 통해 지배적인 불확실성(Dominant Uncertainty)을 줄여야 한다.

따라서 지반역학 매개변수 식별은 통제된 실험(Controlled Experiment), 수학적 모델(Mathematical Model), 최적화(Optimization), 독립적인 검증을 연결하는 반복적 과정(Iterative Process)이다. 압력-침하 계수(Pressure-Sinkage Coefficients), 전단강도 특성(Shear Strength Properties), 변형 매개변수(Deformation Parameters)는 측정 조건(Measurement Conditions)과 모델 가정의 범위 내에서 해석해야 한다. 체계적인 식별 절차(Disciplined Identification Workflow)는 바퀴-지면 예측(Wheel-Ground Prediction)의 신뢰성을 높이고 더욱 안전하고 효율적인 실외 로봇 이동성(Outdoor Robotic Mobility)을 지원한다.
