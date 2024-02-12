<xml xmlns="http://www.w3.org/1999/xhtml">
  <variables>
    <variable type="Number" id="tradeAmount">0.35</variable>
    <variable type="Number" id="tradeType">0</variable>
    <variable type="Number" id="duration">5</variable>
    <variable type="Number" id="durationUnit">t</variable>
    <variable type="Number" id="barrierOffset">0</variable>
    <variable type="Number" id="secondBarrierOffset">0</variable>
    <variable type="Number" id="prediction">0</variable>
    <variable type="Number" id="initialRuns">10</variable>
    <variable type="Number" id="stopLoss">50</variable>
    <variable type="Number" id="takeProfit">100</variable>
    <variable type="Number" id="lostTrades">0</variable>
    <variable type="Number" id="wonTrades">0</variable>
    <variable type="Number" id="totalProfit">0</variable>
    <variable type="Number" id="currentStreak">0</variable>
    <variable type="Number" id="maxLossStreak">3</variable>
    <variable type="Number" id="maxWinStreak">5</variable>
    <variable type="Number" id="martingaleLevel">0</variable>
    <variable type="Number" id="martingaleFactor">2</variable>
  </variables>
  <block type="trade_definition_tradeoptions" id="tradeOptions" x="13" y="13">
    <field name="MARKET_LIST">volidx</field>
    <field name="SUBMARKET_LIST">random_index</field>
    <field name="SYMBOL_LIST">R_100</field>
    <field name="TRADETYPECAT_LIST">callput</field>
    <field name="TYPE_LIST">CALL</field>
    <field name="CANDLEINTERVAL_LIST">60</field>
    <value name="AMOUNT">
      <shadow type="math_number" id="amount">
        <field name="NUM">0.35</field>
      </shadow>
      <block type="variables_get" id="getTradeAmount">
        <field name="VAR" id="tradeAmount">tradeAmount</field>
      </block>
    </value>
    <value name="DURATION">
      <shadow type="math_number" id="duration">
        <field name="NUM">5</field>
      </shadow>
      <block type="variables_get" id="getDuration">
        <field name="VAR" id="duration">duration</field>
      </block>
    </value>
    <field name="DURATIONTYPE_LIST">t</field>
    <value name="BARRIEROFFSET">
      <shadow type="math_number" id="barrierOffset">
        <field name="NUM">0</field>
      </shadow>
      <block type="variables_get" id="getBarrierOffset">
        <field name="VAR" id="barrierOffset">barrierOffset</field>
      </block>
    </value>
    <value name="SECONDBARRIEROFFSET">
      <shadow type="math_number" id="secondBarrierOffset">
        <field name="NUM">0</field>
      </shadow>
      <block type="variables_get" id="getSecondBarrierOffset">
        <field name="VAR" id="secondBarrierOffset">secondBarrierOffset</field>
      </block>
    </value>
    <value name="PREDICTION">
      <shadow type="math_number" id="prediction">
        <field name="NUM">0</field>
      </shadow>
      <block type="variables_get" id="getPrediction">
        <field name="VAR" id="prediction">prediction</field>
      </block>
    </value>
    <statement name="SUBMARKET">
      <block type="trade_definition_market" id="marketDefinition">
        <field name="MARKET_LIST">volidx</field>
        <field name="SUBMARKET_LIST">random_index</field>
        <field name="SYMBOL_LIST">R_100</field>
        <statement name="TRADETYPECAT">
          <block type="trade_definition_tradetype" id="tradeTypeDefinition">
            <field name="TRADETYPECAT_LIST">callput</field>
            <field name="TYPE_LIST">CALL</field>
            <field name="CANDLEINTERVAL_LIST">60</field>
            <statement name="CANDLEINTERVAL">
              <block type="trade_definition_candleinterval" id="candleIntervalDefinition">
                <field name="CANDLEINTERVAL_LIST">60</field>
                <next>
                  <block type="trade_definition_restartbuysell" id="restartOnTrade">
                    <field name="TIME_MACHINE_ENABLED">FALSE</field>
                    <field name="RESTARTONERROR">TRUE</field>
                    <field name="RESTARTONRESET">FALSE</field>
                  </block>
                </next>
              </block>
            </statement>
          </block>
        </statement>
      </block>
    </statement>
  </block>
  <block type="procedures_defnoreturn" id="beforePurchase" x="13" y="238">
    <mutation>
      <arg name="ticks"></arg>
    </mutation>
    <field name="NAME">Before Purchase</field>
    <comment pinned="false" h="80" w="160">Describe this function...</comment>
    <statement name="STACK">
      <block type="controls_if" id="checkStreak">
        <mutation elseif="1" else="1"></mutation>
        <value name="IF0">
          <block type="logic_compare" id="compareStreak">
            <field name="OP">EQ</field>
            <value name="A">
              <block type="variables_get" id="getTradeType">
                <field name="VAR" id="tradeType">tradeType</field>
              </block>
            </value>
            <value name="B">
              <block type="math_number" id="zero">
                <field name="NUM">0</field>
              </block>
            </value>
          </block>
        </value>
        <statement name="DO0">
          <block type="variables_set" id="setTradeType">
            <field name="VAR" id="tradeType">tradeType</field>
            <value name="VALUE">
              <block type="math_number" id="one">
                <field name="NUM">1</field>
              </block>
            </value>
            <next>
              <block type="variables_set" id="setTradeAmount">
                <field name="VAR" id="tradeAmount">tradeAmount</field>
                <value name="VALUE">
                  <block type="math_number" id="initialAmount">
                    <field name="NUM">0.35</field>
                  </block>
                </value>
                <next>
                  <block type="variables_set" id="setMartingaleLevel">
                    <field name="VAR" id="martingaleLevel">martingaleLevel</field>
                    <value name="VALUE">
                      <block type="math_number" id="zero">
                        <field name="NUM">0</field>
                      </block>
                    </value>
                  </block>
                </next>
              </block>
            </next>
          </block>
        </statement>
        <value name="IF1">
          <block type="logic_compare" id="compareStreak">
            <field name="OP">EQ</field>
            <value name="A">
              <block type="variables_get" id="getTradeType">
                <field name="VAR" id="tradeType">tradeType</field>
              </block>
            </value>
            <value name="B">
              <block type="math_number" id="one">
                <field name="NUM">1</field>
              </block>
            </value>
          </block>
        </value>
        <statement name="DO1">
          <block type="variables_set" id="setTradeType">
            <field name="VAR" id="tradeType">tradeType</field>
            <value name="VALUE">
              <block type="math_number" id="two">
                <field name="NUM">2</field>
              </block>
            </value>
            <next>
              <block type="variables_set" id="setTradeAmount">
                <field name="VAR" id="tradeAmount">tradeAmount</field>
                <value name="VALUE">
                  <block type="math_arithmetic" id="martingaleAmount">
                    <field name="OP">MULTIPLY</field>
                    <value name="A">
                      <block type="variables_get" id="getTradeAmount">
                        <field name="VAR" id="tradeAmount">tradeAmount</field>
                      </block>
                    </value>
                    <value name="B">
                      <block type="variables_get" id="getMartingaleFactor">
                        <field name="VAR" id="martingaleFactor">martingaleFactor</field>
                      </block>
                    </statement>
                  </block>
                </statement>
              </block>
            </xml>